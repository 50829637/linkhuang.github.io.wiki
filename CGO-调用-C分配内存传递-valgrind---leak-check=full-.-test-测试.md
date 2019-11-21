```package main
/*
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

int BusiDeal(char* p_pcInData, int p_iInDataLen, char* p_pcOutData, int p_iMaxOutlen, char** p_pcNewOutData)
{
	int i ;
    for(i=0; i<p_iInDataLen; i++ )
	   printf("[%c] ", *(p_pcInData + i));
	printf("\n request data print done.\n");

	strcpy(p_pcInData,"inn");
	strcpy(p_pcOutData,"abc");
	//for(i=0; i<3; i++ )
	//	*(p_pcOutData + i) = 'a';

	*p_pcNewOutData = malloc(1024);
	memset(*p_pcNewOutData,0,1024);
	strcpy(*p_pcNewOutData,"nice to see you");

	return strlen(*p_pcNewOutData);
}
*/
import "C"

import (
	"unsafe"
	"fmt"
)
func main () {
	//var ids []int = []int{1,2,3,5}
	//////var res []byte = make([]byte,100)
	//leng := C.int(len(ids))
	////le := C.Sum((*C.int)(unsafe.Pointer(&ids[0])), leng, (*C.char)(unsafe.Pointer(&res[0])))
	//
	//var res *C.char
	//le := C.Sum2((*C.int)(unsafe.Pointer(&ids[0])), leng, (**C.char)(unsafe.Pointer(&res)))
	//
	//fmt.Println(le)
	//fmt.Println(C.GoString(res))
	//fmt.Println(ids)
	//C.free(unsafe.Pointer(res))

	var newRetPtr *C.char = nil
	inData :=[]byte("123456")
	outData := make([]byte,7);

	iRet := C.BusiDeal((*C.char)(unsafe.Pointer(&inData[0])), 6, (*C.char)(unsafe.Pointer(&outData[0])), 7, &newRetPtr)
	fmt.Printf("inData Buffer:[%s]\n", string(inData))
	fmt.Printf("outData Buffer:[%s]\n", string(outData))
	if newRetPtr != nil {
		fmt.Printf("newData Buffer:[%s]\n", C.GoString(newRetPtr))
		C.free(unsafe.Pointer(newRetPtr))
	}
	fmt.Printf("%d\n", int(iRet))
}
```