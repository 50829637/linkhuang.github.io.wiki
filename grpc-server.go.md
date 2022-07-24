
// Package main implements a MyServer for Greeter service.
package main

import (
	"context"
	"fmt"
	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/exporters/jaeger"
	"go.opentelemetry.io/otel/propagation"
	"go.opentelemetry.io/otel/sdk/resource"
	tracesdk "go.opentelemetry.io/otel/sdk/trace"
	semconv "go.opentelemetry.io/otel/semconv/v1.7.0"
	"go.opentelemetry.io/otel/trace"
	"google.golang.org/grpc"
	"google.golang.org/grpc/metadata"
	"grpctrace/proto"
	"log"
	"net"
	"os"
	"time"
)


const (
	defaultName = "world"
	service     = "trace-demo-service"
	environment = "production"
	id          = 1
)
var (
	tp *tracesdk.TracerProvider
)
// tracerProvider is 返回一个openTelemetry TraceProvider，这里用的是jaeger
func tracerProvider(url string) error {
	fmt.Println("init traceProvider")

	// 创建jaeger provider
	// 可以直接连collector也可以连agent
	exp, err := jaeger.New(jaeger.WithCollectorEndpoint(jaeger.WithEndpoint(url)))
	if err != nil {
		return err
	}
	tp = tracesdk.NewTracerProvider(
		tracesdk.WithBatcher(exp),
		tracesdk.WithResource(resource.NewWithAttributes(
			semconv.SchemaURL,
			semconv.ServiceNameKey.String(service),
			attribute.String("environment", environment),
			attribute.Int64("ID", id),
		)),
	)
	return nil
}

type MyServer struct {
	iReqCnts int64
}
func UnaryLoggerInterceptor(ctx context.Context, req interface{}, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (resp interface{}, err error) {
	log.Println("start:"+time.Now().Format("2006-01-02 15:04:05") + " " + info.FullMethod)

	var traceID, spanID string
	md, ok := metadata.FromIncomingContext(ctx)
	if ok {
		for k,vals := range md {
			//fmt.Printf("key:[%s]=vals:[%s]\n", k, vals)
			fmt.Printf("UnaryLoggerInterceptor -> md: %s=%s\n", k, vals[0])
		}
		traceIDs, ok2 := md["trace-id"]
		if ok2 && len(traceIDs) > 0 {
			traceID = traceIDs[0]
		}
		spanIDs, ok2 := md["span-id"]
		if ok2 && len(spanIDs) > 0 {
			spanID = spanIDs[0]
		}
	}

	//new context
	carrier := propagation.HeaderCarrier{}
	carrier.Set("trace-id", traceID)

	var propagator = otel.GetTextMapPropagator()
	pctx := propagator.Extract(ctx, carrier)

	fmt.Printf("carrier:[%v]\n", carrier)
	fmt.Printf("propagator pctx:[%v]\n", pctx)

	tr := tp.Tracer("GRPC微服务组件")

	fmt.Println("parent trace-id : ", traceID, " , parent span : ", spanID)

	traceid, _ := trace.TraceIDFromHex(traceID)
	spanid, _ := trace.SpanIDFromHex(spanID)

	spanCtx := trace.NewSpanContext(trace.SpanContextConfig{
		TraceID:    traceid,
		SpanID:     spanid,
		TraceFlags: trace.FlagsSampled, //这个没写，是不会记录的
		TraceState: trace.TraceState{},
		Remote:     true,
	})
	fmt.Printf("spanCtx:[%v].\n", spanCtx)

	// 不用pctx，不会把spanctx当做parentCtx
	sct := trace.ContextWithRemoteSpanContext(pctx, spanCtx)
	fmt.Printf("sct:[%v]\n", sct)

	_, span := tr.Start(sct, "GRPC微服务，方法:" + info.FullMethod)
	defer span.End()
	fmt.Printf("sct -> new span, span:[%v]\n", span)

	sc := span.SpanContext()
	fmt.Println("trace:", sc.TraceID().String(), ", span: ", sc.SpanID())

	resp, err = handler(sct, req)
	if err != nil {
		log.Println("error:"+time.Now().Format("2006-01-02 15:04:05") + " " + err.Error())
		return resp, err
	}

	log.Println("end:"+time.Now().Format("2006-01-02 15:04:05") + " " + info.FullMethod)
	time.Sleep(1*time.Second)

	return resp, nil
}
func UnaryLoggerInterceptor2(ctx context.Context, req interface{}, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (resp interface{}, err error) {
	log.Println("two -> start:"+time.Now().Format("2006-01-02 15:04:05") + " " + info.FullMethod)

	resp, err = handler(ctx, req)
	if err != nil {
		log.Println("error:"+time.Now().Format("2006-01-02 15:04:05") + " " + err.Error())
		return resp, err
	}

	log.Println("two -> end:"+time.Now().Format("2006-01-02 15:04:05") + " " + info.FullMethod)

	return resp, nil
}
func UnaryLoggerInterceptor3(ctx context.Context, req interface{}, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (resp interface{}, err error) {
	log.Println("three -> start:"+time.Now().Format("2006-01-02 15:04:05") + " " + info.FullMethod)

	resp, err = handler(ctx, req)
	if err != nil {
		log.Println("error:"+time.Now().Format("2006-01-02 15:04:05") + " " + err.Error())
		return resp, err
	}

	log.Println("three -> end:"+time.Now().Format("2006-01-02 15:04:05") + " " + info.FullMethod)

	return resp, nil
}
func (s *MyServer) Init() error {
	fmt.Printf("MyServer be Inited.\n")
	s.iReqCnts = 0
	return nil
}
func (s *MyServer) SayHello(ctx context.Context, in *proto.HelloRequest) (*proto.HelloReply, error) {
	s.iReqCnts ++
	fmt.Printf("Count:[%d], Received: [%s]\n", s.iReqCnts, in.GetName())

	return &proto.HelloReply{
		Message: "Hello " + in.GetName(),
	}, nil
}

func main() {
	if len(os.Args) < 2 {
		fmt.Printf("please run: %s listen_addr\n", os.Args[0])
		return
	}
	lisAddr := os.Args[1]
	fmt.Printf("listen addr:[%s]\n", lisAddr)

	//listen address
	lis, err := net.Listen("tcp", lisAddr)
	if err != nil {
		log.Fatalf("failed to listen: %v", err)
	}
	fmt.Printf("listen(%s) succed.\n", lisAddr)

	err = tracerProvider("http://127.0.0.1:14268/api/traces")
	if err != nil {
		log.Fatal(err)
	}
	otel.SetTracerProvider(tp)

	// 添加多个一元rpc拦截器
	unaryInterceptorChain := grpc.ChainUnaryInterceptor(UnaryLoggerInterceptor,UnaryLoggerInterceptor2,UnaryLoggerInterceptor3)
	//s := grpc.NewServer(grpc.UnaryInterceptor(unaryInterceptorChain))
	s := grpc.NewServer(unaryInterceptorChain)
	mysvr := MyServer{}
	mysvr.Init()
	fmt.Printf("new Server --> succed.\n")

	//service.RegisterGreeterMyServer(s, &MyServer{})
	proto.RegisterHelloWorldServiceServer(s, &mysvr)

	fmt.Printf("registe Server succ, enter Serveing.\n")
	if err := s.Serve(lis); err != nil {
		log.Fatalf("failed to serve: %v", err)
	}

	return
}
