package main
/*
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

//int loop(int** list_data, int leng, char** data)
//{
//  int* m = (int*)list_data;
//  int sum = 0;
//  int i;
//  for(i=0; i<leng; i++)
//  {
//    sum += m[i];
//  }
//  *data = "finised task";
//  return sum;
//}
int Sum(int* list_data, int leng, char* p_retData)
{
	int sum = 0;
	int i;
	for(i=0; i<leng; i++)
	{
		sum += list_data[i];
	}

	strcpy(p_retData,"nice to see you");
	return sum;
}
int Sum2(int* list_data, int leng, char** p_retData)
{
	int sum = 0;
	int i;
	for(i=0; i<leng; i++)
	{
		sum += list_data[i];
	}

	*p_retData = malloc(100);
	memset(*p_retData,0,100);
	strcpy(*p_retData,"nice to see you");

	return sum;
}
int ShowChar(char* p_pcData, int p_iDataLen)
{
	int i ;
    for(i=0; i<p_iDataLen; i++ )
	   printf("[%x] ", *(p_pcData + i));
	printf("\n done\n");

	return 99;
}
*/
import "C"

import (
	"unsafe"
	"fmt"
)
func main () {
	var ids []int = []int{1,2,3,5}
	////var res []byte = make([]byte,100)
	leng := C.int(len(ids))
	//le := C.Sum((*C.int)(unsafe.Pointer(&ids[0])), leng, (*C.char)(unsafe.Pointer(&res[0])))

	var res *C.char
	le := C.Sum2((*C.int)(unsafe.Pointer(&ids[0])), leng, (**C.char)(unsafe.Pointer(&res)))

	fmt.Println(le)
	fmt.Println(C.GoString(res))
	fmt.Println(ids)
	C.free(unsafe.Pointer(res))

	//msg :=[]byte("123456")
	//iRet := C.ShowChar((*C.char)(unsafe.Pointer(&msg[0])), 6)
	//fmt.Printf("%d\n", )
}
