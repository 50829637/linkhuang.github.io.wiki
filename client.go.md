/*
 *
 * Copyright 2015 gRPC authors.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */

// Package main implements a client for Greeter service.
package main

import (
	"context"
	"flag"
	"fmt"
	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/exporters/jaeger"
	"go.opentelemetry.io/otel/sdk/resource"
	tracesdk "go.opentelemetry.io/otel/sdk/trace"
	semconv "go.opentelemetry.io/otel/semconv/v1.7.0"
	"google.golang.org/grpc"
	"google.golang.org/grpc/metadata"
	"grpctrace/proto"
	"log"
	"time"
)

const (
	defaultName = "world"
	service     = "trace-demo-service"
	environment = "production"
	id          = 1
)

var (
	g_cmd   = flag.String("cmd", "", "call SayHello/CallLink/GetFeature/ListFeatures/RecordRoute/RouteChat service")
	g_name  = flag.String("name", "Hello", "for call SayHello service")
	g_addr  = flag.String("addr","127.0.0.1:50051","grpc server's addr")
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

//func ClientUnaryLoggerInterceptor(ctx context.Context, method string, req, reply interface{}, cc *grpc.ClientConn, invoker grpc.UnaryInvoker, opts ...grpc.CallOption) error {
//	fmt.Println("--- unaryCall ---")
//
//	// 创建metadata到context中.
//	md := metadata.Pairs("timestamp", time.Now().Format(time.StampNano))
//	ctx := metadata.NewOutgoingContext(context.Background(), md)
//
//	// 使用metadata的上下文创建RPC
//	var header, trailer metadata.MD
//	r, err := c.UnaryEcho(ctx, &pb.HelloRequest{Name: "unaryCall"}, grpc.Header(&header), grpc.Trailer(&trailer))
//	if err != nil {
//		log.Fatalf("调用UnaryEcho失败:%v", err)
//	}
//
//	if t, ok := header["timestamp"]; ok {
//		fmt.Printf("timestamp from header:\n")
//		for i, e := range t {
//			fmt.Printf("%d.%s\n", i, e)
//		}
//	} else {
//		log.Fatal("需要timestamp，但header中不存在timestamp")
//	}
//
//	if l, ok := header["location"]; ok {
//		fmt.Printf("location from header:\n")
//		for i, e := range l {
//			fmt.Printf(" %d. %s\n", i, e)
//		}
//	} else {
//		log.Fatal("需要location，但是header中不存在location")
//	}
//	fmt.Println("response:")
//	fmt.Printf(" - %s\n", r.Message)
//
//	if t, ok := trailer["timestamp"]; ok {
//		fmt.Printf("timestamp from trailer:\n")
//		for i, e := range t {
//			fmt.Printf(" %d. %s\n", i, e)
//		}
//	} else {
//		log.Fatal("需要timestamp，但header中不存在timestamp")
//	}
//
//	return nil
//}
//客户端一元拦截器
func UnaryClientOrderInterceptor(ctx context.Context, method string, req, reply interface{}, cc *grpc.ClientConn, invoker grpc.UnaryInvoker, opts ...grpc.CallOption) (err error) {
	log.Println("=========[client interceptor] ",  method)

	tr := tp.Tracer("客户端调用库")
	//tr := otel.Tracer("component-main")
	spanCtx, span := tr.Start(ctx, "客户端调用发起")
	defer span.End()

	md := metadata.Pairs("trace-id",span.SpanContext().TraceID().String(),"span-id", span.SpanContext().SpanID().String())
	newCtx := metadata.NewOutgoingContext(spanCtx,md)
	//newCtx := metadata.AppendToOutgoingContext(ctx, "key1", "one1", "key2", "one2")

	fmt.Printf("client traceID:[%s], client span id:[%s]\n", span.SpanContext().TraceID().String(), span.SpanContext().SpanID().String())

	err = invoker(newCtx, method, req, reply, cc, opts...)
	if err != nil {
		log.Println("invoke method err.", err)
	}

	log.Println("=========[client interceptor] end. reply : ", reply)
	return
}
func CallSayHello( c proto.HelloWorldServiceClient ) {
	ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)

	//md := metadata.Pairs("key1","one1","key2", "one2")
	//newCtx := metadata.NewOutgoingContext(ctx,md)
	//newCtx := metadata.AppendToOutgoingContext(ctx, "key1", "one1", "key2", "one2")

	r, err := c.SayHello(ctx, &proto.HelloRequest{Name: *g_name})
	if err != nil {
		log.Fatalf("could not greet: %v", err)
	}
	log.Printf("SayHello return Greeting: %s", r.GetMessage())
	cancel()
	return
}
func main() {
	flag.Parse()
	if len(*g_cmd) <= 0 {
		flag.PrintDefaults()
		return
	}

	var err error
	err = tracerProvider("http://127.0.0.1:14268/api/traces")
	if err != nil {
		log.Fatal(err)
	}
	otel.SetTracerProvider(tp)


	// Set up a connection to the server.
	conn, err := grpc.Dial(*g_addr, grpc.WithInsecure(), grpc.WithBlock(), grpc.WithUnaryInterceptor(UnaryClientOrderInterceptor))
	if err != nil {
		log.Fatalf("did not connect: %v", err)
	}
	defer conn.Close()
	c := proto.NewHelloWorldServiceClient(conn)

	//execute commands
	switch  {
	case *g_cmd == "SayHello":
		CallSayHello(c)
	default:
		log.Printf("not support cmd.[%s]", g_cmd)
	}

	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	defer func(ctx context.Context) {
		ctx, cancel = context.WithTimeout(ctx, time.Second*5)
		defer cancel()
		if err := tp.Shutdown(ctx); err != nil {
			log.Fatal(err)
		}
	}(ctx)

	fmt.Printf("done.\n")
	return
}
