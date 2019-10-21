# 1、生成私钥
* openssl genrsa -out key.pem 1024  
`-out 指定生成文件，此文件包含公钥和私钥两部分，所以即可以加密，也可以解密`  
`1024 生成密钥的长度`  

# 2、提取PEM格式公钥
* openssl rsa -in key.pem -pubout -out pubkey.pem  
`-in 指定输入的密钥文件`  
`-out 指定提取生成公钥的文件(PEM公钥格式)`  

# 3、提取PEM RSAPublicKey格式公钥
* openssl rsa -in key.pem -RSAPublicKey_out -out pubkey.pem  
`-in 指定输入的密钥文件`  
`-out 指定提取生成公钥的文件(PEM RSAPublicKey格式)`  

# 4、公钥加密文件
* openssl rsautl -encrypt -in input.file -inkey pubkey.pem -pubin -out output.file  
`-in 指定被加密的文件`  
`-inkey 指定加密公钥文件`  
`-pubin 表面是用纯公钥文件加密`  
`-out 指定加密后的文件`  

# 5、私钥解密文件
* openssl rsautl -decrypt -in input.file -inkey key.pem -out output.file  
`-in 指定需要解密的文件`  
`-inkey 指定私钥文件`  
`-out 指定解密后的文件`  

# 6、RSA系列函数
`//初始化一个RSA结构`  
`RSA * RSA_new(void);`  

`//释放一个RSA结构`  
`voidRSA_free(RSA *rsa);`  

`//RSA私钥产生函数`  
`//产生一个模为num位的密钥对，e为公开的加密指数，一般为65537（0x10001）`  
`RSA *RSA_generate_key(intnum, unsigned longe,void(*callback)(int,int,void*),void*cb_arg);`  

`//判断位数函数, 返回RSA模的位数`  
`intRSA_size(constRSA *rsa);`  

`//测试p、q是否为素数`  
`intRSA_check_key(RSA *rsa);`  

# 7、PEM系列函数
* //从文件中加载RSAPublicKey格式公钥证书
* RSA *PEM_read_RSAPublicKey(FILE*fp, RSA **x, pem_password_cb *cb, void*u);
 
* //从BIO重加载RSAPublicKey格式公钥证书
* RSA *PEM_read_bio_RSAPublicKey(BIO *bp, RSA **x, pem_password_cb *cb, void*u);
 
* //输出RSAPublicKey公钥证书到文件
* intPEM_write_RSAPublicKey(FILE*fp, RSA *x);
 
* //输出RSAPublicKey公钥证书到BIO
* intPEM_write_bio_RSAPublicKey(BIO *bp, RSA *x);

# 8、RSA加密API
`int RSA_public_encrypt(int flen, unsigned char*from, unsigned char*to, RSA *rsa, intpadding);`
`参数说明：`
`flen: 要加密信息长度`
`from: 要加密信息`
`to: 加密后的信息`
`padding: 采取的加密方案, 分为: RSA_PKCS1_PADDING, RSA_PKCS1_OAEP_PADDING, RSA_SSLV23_PADDING, RSA_NO_PADDING`

# 9、RSA解密API
> `int RSA_private_decrypt(int flen, unsigned char*from, unsigned char*to, RSA *rsa, int padding);`
> `参数说明：`
>     `flen: 要解密的信息长度`
>     `from: 要解密的信息`
>     `to: 解密后的信息`
>     `padding: 采取的解密方案`

# 10、RSA编程示例 加/解密
`
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<openssl/rsa.h>
#include<openssl/pem.h>
#include<openssl/err.h>
 
#define PRIKEY "prikey.pem"
#define PUBKEY "pubkey.pem"
#define BUFFSIZE 4096
 
/************************************************************************
 * RSA加密解密函数
 *
 * file: test_rsa_encdec.c
 * gcc -Wall -O2 -o test_rsa_encdec test_rsa_encdec.c -lcrypto -lssl
 *
 * author: tonglulin@gmail.com by www.qmailer.net
 ************************************************************************/
 
char*my_encrypt(char*str,char*pubkey_path)
{
    RSA *rsa = NULL;
    FILE*fp = NULL;
    char*en = NULL;
    intlen = 0;
    intrsa_len = 0;
 
    if((fp = fopen(pubkey_path,"r")) == NULL) {
        returnNULL;
    }
 
    /* 读取公钥PEM，PUBKEY格式PEM使用PEM_read_RSA_PUBKEY函数 */
    if((rsa = PEM_read_RSAPublicKey(fp, NULL, NULL, NULL)) == NULL) {
        returnNULL;
    }
 
    RSA_print_fp(stdout, rsa, 0);
 
    len = strlen(str);
    rsa_len = RSA_size(rsa);
 
    en = (char*)malloc(rsa_len + 1);
    memset(en, 0, rsa_len + 1);
 
    if(RSA_public_encrypt(rsa_len, (unsigned char*)str, (unsigned char*)en, rsa, RSA_NO_PADDING) < 0) {
        returnNULL;
    }
 
    RSA_free(rsa);
    fclose(fp);
 
    returnen;
}
 
char*my_decrypt(char*str,char*prikey_path)
{
    RSA *rsa = NULL;
    FILE*fp = NULL;
    char*de = NULL;
    intrsa_len = 0;
 
    if((fp = fopen(prikey_path,"r")) == NULL) {
        returnNULL;
    }
 
    if((rsa = PEM_read_RSAPrivateKey(fp, NULL, NULL, NULL)) == NULL) {
        returnNULL;
    }
 
    RSA_print_fp(stdout, rsa, 0);
 
    rsa_len = RSA_size(rsa);
    de = (char*)malloc(rsa_len + 1);
    memset(de, 0, rsa_len + 1);
 
    if(RSA_private_decrypt(rsa_len, (unsigned char*)str, (unsigned char*)de, rsa, RSA_NO_PADDING) < 0) {
        returnNULL;
    }
 
    RSA_free(rsa);
    fclose(fp);
 
    returnde;
}
 
intmain(intargc,char*argv[])
{
    char*src = "hello, world!";
    char*en = NULL;
    char*de = NULL;
 
    printf("src is: %s\n", src);
 
    en = my_encrypt(src, PUBKEY);
    printf("enc is: %s\n", en);
 
    de= my_decrypt(en, PRIKEY);
    printf("dec is: %s\n", de);
 
    if(en != NULL) {
        free(en);
    }
 
    if(de != NULL) {
        free(de);
    }
 
    return0;
}
`

