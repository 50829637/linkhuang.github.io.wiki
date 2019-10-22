#0、参考文献
https://blog.csdn.net/d_a_r_k/article/details/51849740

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

# 5.0 私钥加密/公钥解密
* openssl rsautl -sign -in msg.txt -inkey private.pem -out enc.txt
* openssl rsautl -verify -in enc.txt -inkey public.pem -pubin -out dec.txt

# 6、RSA系列函数
`//初始化一个RSA结构`  
`RSA * RSA_new(void);`  

`//释放一个RSA结构`  
`void RSA_free(RSA *rsa);`  

`//RSA私钥产生函数`  
`//产生一个模为num位的密钥对，e为公开的加密指数，一般为65537（0x10001）`  
`RSA *RSA_generate_key(intnum, unsigned longe,void(*callback)(int,int,void*),void*cb_arg);`  

`//判断位数函数, 返回RSA模的位数`  
`int RSA_size(constRSA *rsa);`  

`//测试p、q是否为素数`  
`int RSA_check_key(RSA *rsa);`  

# 7、PEM系列函数
`//从文件中加载RSAPublicKey格式公钥证书`  
`RSA *PEM_read_RSAPublicKey(FILE*fp, RSA **x, pem_password_cb *cb, void*u);`  

`//从BIO重加载RSAPublicKey格式公钥证书`  
`RSA *PEM_read_bio_RSAPublicKey(BIO *bp, RSA **x, pem_password_cb *cb, void*u);`  

`//输出RSAPublicKey公钥证书到文件`  
`int PEM_write_RSAPublicKey(FILE*fp, RSA *x);`  

`//输出RSAPublicKey公钥证书到BIO`  
`int PEM_write_bio_RSAPublicKey(BIO *bp, RSA *x);`  

# 8、RSA加密API
`int RSA_public_encrypt(int flen, unsigned char*from, unsigned char*to, RSA *rsa, intpadding);`  
`参数说明：`  
`flen: 要加密信息长度`  
`from: 要加密信息`  
`to: 加密后的信息`  
`padding: 采取的加密方案, 分为: RSA_PKCS1_PADDING, RSA_PKCS1_OAEP_PADDING, RSA_SSLV23_PADDING, RSA_NO_PADDING`  

# 9、RSA解密API
`int RSA_private_decrypt(int flen, unsigned char*from, unsigned char*to, RSA *rsa, int padding);`  
`参数说明：`  
 `flen: 要解密的信息长度`  
 `from: 要解密的信息`  
 `to: 解密后的信息`  
 `padding: 采取的解密方案`  

# 10、RSA编程示例 加/解密
```c++
#include <stdio.h>  
#include <stdlib.h>  
#include <string.h>  
#include <openssl/rsa.h>  
#include <openssl/pem.h>  
#include <openssl/err.h>  
 
#define PRIKEY "prikey.pem"  
#define PUBKEY "pubkey.pem"  
#define BUFFSIZE 4096  
 
char* my_encrypt(char* str,char* pubkey_path)  
{  
    RSA *rsa = NULL;  
    FILE*fp = NULL;  
    char*en = NULL;  
    int len = 0;  
    int rsa_len = 0;  
    
    if((fp = fopen(pubkey_path,"r")) == NULL) {  
        return NULL;  
    }  
    
    /* 读取公钥PEM，PUBKEY格式PEM使用PEM_read_RSA_PUBKEY函数 */  
    if((rsa = PEM_read_RSAPublicKey(fp, NULL, NULL, NULL)) == NULL) {  
        return NULL;  
    }  
    
    RSA_print_fp(stdout, rsa, 0);  
    
    len = strlen(str);  
    rsa_len = RSA_size(rsa);  
    
    en = (char*)malloc(rsa_len + 1);  
    memset(en, 0, rsa_len + 1);  
    
    if(RSA_public_encrypt(rsa_len, (unsigned char*)str, (unsigned char*)en, rsa, RSA_NO_PADDING) < 0) {  
        return NULL;  
    }  
   
    RSA_free(rsa);  
    fclose(fp);  
   
    return en;
}  
  
char* my_decrypt(char* str, char* prikey_path)  
{  
    RSA * rsa = NULL;  
    FILE* fp = NULL;  
    char* de = NULL;  
    int rsa_len = 0;  
   
    if((fp = fopen(prikey_path,"r")) == NULL) {  
        return NULL;  
    }  
   
    if((rsa = PEM_read_RSAPrivateKey(fp, NULL, NULL, NULL)) == NULL) {  
        return NULL;  
    }  
    
    RSA_print_fp(stdout, rsa, 0);  
    
    rsa_len = RSA_size(rsa);  
    de = (char*)malloc(rsa_len + 1);  
    memset(de, 0, rsa_len + 1);  
    
    if(RSA_private_decrypt(rsa_len, (unsigned char*)str, (unsigned char*)de, rsa, RSA_NO_PADDING) < 0) {  
        return NULL;  
    }  
    
    RSA_free(rsa);  
    fclose(fp);  
    
    return de; 
}  
  
int main(int argc,char*argv[])  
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
   
    return 0;  
}  
```
# 11、生成密钥
```c++
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <openssl/bn.h>
#include <openssl/rsa.h>
#include <openssl/pem.h>
 
int main(int argc,char* argv[])
{
    /* 产生RSA密钥 */
    RSA *rsa = RSA_generate_key(1024, 65537, NULL, NULL);
 
    printf("BIGNUM: %s\n", BN_bn2hex(rsa->n));
 
    /* 提取私钥 */
    printf("PRIKEY:\n");
    PEM_write_RSAPrivateKey(stdout, rsa, NULL, NULL, 0, NULL, NULL);
 
    /* 提取公钥 */
    unsignedchar* n_b = (unsigned char*)calloc(RSA_size(rsa),sizeof(unsigned char));
    unsignedchar* e_b = (unsigned char*)calloc(RSA_size(rsa),sizeof(unsigned char));
 
    intn_size = BN_bn2bin(rsa->n, n_b);
    intb_size = BN_bn2bin(rsa->e, e_b);
 
    RSA *pubrsa = RSA_new();
    pubrsa->n = BN_bin2bn(n_b, n_size, NULL);
    pubrsa->e = BN_bin2bn(e_b, b_size, NULL);
 
    printf("PUBKEY: \n");
    PEM_write_RSAPublicKey(stdout, pubrsa);
 
    RSA_free(rsa);
    RSA_free(pubrsa);
 
    return 0;
}
```

# 12、PEM/BIGNUM公钥转换示例
```c++
#include <stdlib.h>
#include <string.h>
#include <openssl/rsa.h>
#include <openssl/pem.h>
 
constchar*n = "C7301B330C4E123E4FA9F54F49121E8CE07974D8BFEF1D39EC9245D573D66E7FAC258F86E2B0816C6BA875F10673E655E6A8DF48DEFDDB655E253ED5A4A0FBAD50D68E91D0459F9F2377BB8CA1583E3F83C06343A5A1177C903F498A6D14015CC975522BE4446CD1EB87E88EF05A863AF0DD7C4D413CF603EDF4893EEC063BE3";
 
constchar*pubkey = "-----BEGIN RSA PUBLIC KEY-----\nMIGJAoGBAMcwGzMMThI+T6n1T0kSHozgeXTYv+8dOeySRdVz1m5/rCWPhuKwgWxr\nqHXxBnPmVeao30je/dtlXiU+1aSg+61Q1o6R0EWfnyN3u4yhWD4/g8BjQ6WhF3yQ\nP0mKbRQBXMl1UivkRGzR64fojvBahjrw3XxNQTz2A+30iT7sBjvjAgMBAAE=\n-----END RSA PUBLIC KEY-----";
 
int main(int argc,char* argv[])
{
    RSA    *rsa = NULL;
    BIO    *bio = NULL;
    BIGNUM *bne = NULL;
    BIGNUM *bnn = NULL;
    FILE* fp = NULL;
    unsigned long e = 65537;
 
    if(argc < 2) {
        printf("%s pem|bignum args\n", argv[0]);
        return -1;
    }
 
    /* 将PEM转换为大数字符串 */
    if(strcasecmp(argv[1],"bignum") == 0) {
        if(argc == 3) {
            /* 从外部文件读 */
            fp = fopen(argv[2],"r");
            if(fp == NULL) {
                return -1;
            }
 
            rsa = PEM_read_RSAPublicKey(fp, &rsa, NULL, NULL);
            if(rsa == NULL) {
                return -1;
            }
        }
        else{
            /* 从内存数据读 */
            bio = BIO_new(BIO_s_mem());
            BIO_puts(bio, pubkey);
 
            rsa = PEM_read_bio_RSAPublicKey(bio, &rsa, NULL, NULL);
            if(rsa == NULL) {
                return -1;
            }
        }
 
        RSA_print_fp(stdout, rsa, 0);
        printf("%s\n", BN_bn2hex(rsa->n));
        printf("%s\n", BN_bn2hex(rsa->e));
 
        if(argc == 3) {
            fclose(fp);
        }
        else{
            BIO_free(bio);
        }
        RSA_free(rsa);
    }
    /* 将大数字符串转换为PEM文件 */
    elseif(strcasecmp(argv[1], "pem") == 0) {
        bne = BN_new();
        if(bne == NULL) {
            return -1;
        }
 
        bnn = BN_new();
        if(bnn == NULL) {
            BN_free(bne);
            return -1;
        }
 
        rsa = RSA_new();
        if(rsa == NULL) {
            BN_free(bnn);
            BN_free(bne);
            return -1;
        }
 
        rsa->e = bne;
        rsa->n = bnn;
 
        /* 设置模数 */
        BN_set_word(bne, e);
        if(argc == 3) {
            BN_hex2bn(&bnn, argv[2]);
        }
        else{
            BN_hex2bn(&bnn, n);
        }
 
        PEM_write_RSAPublicKey(stdout, rsa);
 
        RSA_free(rsa);
    }
    else{
        return -1;
    }
 
    return 0;
}
```
# 13、在内存中生成对称密钥，并转换成字符串，然后再使用字符串形式密钥加/解密
```c++
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <string>
#include <openssl/rsa.h>
#include <openssl/pem.h>
#include <openssl/err.h>
 
#define PRIKEY "/data/linkhuang/private.pem"
#define PUBKEY "/data/linkhuang/pubkey.pem"
#define BUFFSIZE 4096
 
char* my_encrypt( char* str, char* pubkey_path )
{
    RSA *rsa = NULL;
    FILE*fp = NULL;
    char*en = NULL;
    int len = 0;
    int rsa_len = 0;
 
    if((fp = fopen(pubkey_path,"r")) == NULL) {
		printf("fopen(%s) failed. msg:[%s]\n", pubkey_path, strerror(errno));
        return NULL;
    }
	//printf("fopen(%s) succ.\n", pubkey_path);

    /* 读取公钥PEM，PUBKEY格式PEM使用PEM_read_RSA_PUBKEY函数 */
   // if((rsa = PEM_read_RSAPublicKey(fp, NULL, NULL, NULL)) == NULL) {
	if((rsa = PEM_read_RSA_PUBKEY(fp, NULL, NULL, NULL)) == NULL) {
		printf("PEM_read_RSAPublicKey failed.\n");
        return NULL;
    }
 
    //RSA_print_fp(stdout, rsa, 0);
 
    len = strlen(str);
    rsa_len = RSA_size(rsa);
 
    en = (char*)malloc(rsa_len + 1);
    memset(en, 0, rsa_len + 1);
 
    if(RSA_public_encrypt(rsa_len, (unsigned char*)str, (unsigned char*)en, rsa, RSA_NO_PADDING) < 0) {
		printf("RSA_public_encrypt failed.\n");
        return NULL;
    }
 
    RSA_free(rsa);
    fclose(fp);
 
    return en;
}
char* my_decrypt(char* str,char* prikey_path)
{
    RSA * rsa = NULL;
    FILE* fp = NULL;
    char* de = NULL;
    int rsa_len = 0;
 
    if((fp = fopen(prikey_path,"r")) == NULL) {
        return NULL;
    }
	//printf("fopen(%s) succ.\n", prikey_path);

    if((rsa = PEM_read_RSAPrivateKey(fp, NULL, NULL, NULL)) == NULL) {
        return NULL;
    }
 
    //RSA_print_fp(stdout, rsa, 0);
 
    rsa_len = RSA_size(rsa);
    de = (char*)malloc(rsa_len + 1);
    memset(de, 0, rsa_len + 1);
 
    if(RSA_private_decrypt(rsa_len, (unsigned char*)str, (unsigned char*)de, rsa, RSA_NO_PADDING) < 0) {
        return NULL;
    }
 
    RSA_free(rsa);
    fclose(fp);
 
    return de;
}

int gen_pub_pri_key(std::string& p_strPriKey, std::string& p_strPubKey) 
{
	char priKey[10240], pubKey[10240];

	RSA *rsa = RSA_generate_key(1024, 65537, NULL, NULL);

	printf("gen_pub_pri_key PRIKEY:\n\n");
	PEM_write_RSAPrivateKey(stdout, rsa, NULL, NULL, 0, NULL, NULL);

	printf("gen_pub_pri_key PUBKEY: \n\n");
	//PEM_write_RSAPublicKey(stdout, rsa);
	PEM_write_RSA_PUBKEY(stdout, rsa);

	//--------------------------------------------------
	BIO    *bio = NULL;
	bio = BIO_new(BIO_s_mem());
	PEM_write_bio_RSAPrivateKey(bio, rsa, NULL, NULL, 0, NULL, NULL);

	memset(priKey,0,sizeof(priKey));
	int iLen = BIO_read(bio, priKey, sizeof(priKey)-1);
	printf("program private key:[%d],\n[%s]\n", iLen, priKey);
	BIO_free(bio);

	//--------------------------------------------------
	bio = BIO_new(BIO_s_mem());
	//PEM_write_bio_RSAPublicKey(bio, rsa);
	PEM_write_bio_RSA_PUBKEY(bio, rsa);

	memset(pubKey,0,sizeof(pubKey));
	iLen = BIO_read(bio, pubKey, sizeof(pubKey)-1);
	printf("program public key:[%d],\n[%s]\n", iLen, pubKey);
	BIO_free(bio);

	//--------------------------------------------------
	RSA_free(rsa);
	
	p_strPriKey = priKey;
	p_strPubKey = pubKey;
	return 0;
}
int parse_pri_pub_key(std::string& p_strPriKey, std::string& p_strPubKey) 
{
	RSA *rsa = RSA_new();

	BIO *bio = NULL;

	bio = BIO_new(BIO_s_mem());
	BIO_write(bio, (const void *)p_strPriKey.c_str(), p_strPriKey.length());
	PEM_read_bio_RSAPrivateKey(bio, &rsa, NULL, NULL);
	printf("parse_pri_pub_key PRIKEY:\n\n");
	PEM_write_RSAPrivateKey(stdout, rsa, NULL, NULL, 0, NULL, NULL);
	BIO_free(bio);

	bio = BIO_new(BIO_s_mem());
	BIO_write(bio, (const void *)p_strPubKey.c_str(), p_strPubKey.length());
	//PEM_read_bio_RSAPublicKey(bio, &rsa, NULL, NULL);
	PEM_read_bio_RSA_PUBKEY(bio, &rsa, NULL, NULL);
	printf("parse_pri_pub_key PUBKEY: \n\n");
	//PEM_write_RSAPublicKey(stdout, rsa);
	PEM_write_RSA_PUBKEY(stdout, rsa);
	BIO_free(bio);

	RSA_free(rsa);
	return 0;
}
char* my_encrypt_with_pubkey( char* str, std::string& p_strPubKey, int& p_iRetLen )
{
	//-------------------------------------------------------------------------------------
	char* en = NULL;
	int   len = 0;
	int   rsa_len = 0;

	RSA*  rsa = RSA_new();
	BIO*  bio = NULL;
	
	bio = BIO_new(BIO_s_mem());
	BIO_write(bio, (const void *)p_strPubKey.c_str(), p_strPubKey.length());
	//PEM_read_bio_RSAPublicKey(bio, &rsa, NULL, NULL);
	PEM_read_bio_RSA_PUBKEY(bio, &rsa, NULL, NULL);
	
	//-------------------------------------------------------------------------------------
	len = strlen(str);
	rsa_len = RSA_size(rsa);

	en = (char*)malloc(rsa_len + 1);
	memset(en, 0, rsa_len + 1);

	if( (p_iRetLen = RSA_public_encrypt(rsa_len, (unsigned char*)str, (unsigned char*)en, rsa, RSA_NO_PADDING)) < 0) 
	{
		p_iRetLen = 0 ;
		printf("RSA_public_encrypt failed.\n");

		BIO_free(bio);
		RSA_free(rsa);
		return NULL;
	}

	BIO_free(bio);
	RSA_free(rsa);
	return en;
}
char* my_decrypt_with_prikey( char* str, std::string& p_strPriKey, int& p_iRetLen )
{
	char* de = NULL;
	int rsa_len = 0;

	RSA*  rsa = RSA_new();
	BIO*  bio = NULL;

	bio = BIO_new(BIO_s_mem());
	BIO_write(bio, (const void *)p_strPriKey.c_str(), p_strPriKey.length());
	PEM_read_bio_RSAPrivateKey(bio, &rsa, NULL, NULL);

	rsa_len = RSA_size(rsa);
	de = (char*)malloc(rsa_len + 1);
	memset(de, 0, rsa_len + 1);

	if( (p_iRetLen = RSA_private_decrypt(rsa_len, (unsigned char*)str, (unsigned char*)de, rsa, RSA_NO_PADDING)) < 0) 
	{
		p_iRetLen = 0 ;
		BIO_free(bio);
		RSA_free(rsa);
		return NULL;
	}
	BIO_free(bio);
	RSA_free(rsa);
	return de;
}

int main(int argc,char* argv[])
{
    char*src = "hello, world!";
    char*en = NULL;
    char*de = NULL;
 
    printf("one src is: %s\n", src);
 
    en = my_encrypt(src, PUBKEY);
    //printf("one encrypt is: %s\n", en);
 
    de= my_decrypt(en, PRIKEY);
    printf("two decrypt is: %s\n", de);
 
    if(en != NULL) {
        free(en);
    }
 
    if(de != NULL) {
        free(de);
    }
	
	std::string str_pri_key = "" , str_pub_key = "" ;
	gen_pub_pri_key(str_pri_key, str_pub_key);
	parse_pri_pub_key(str_pri_key, str_pub_key);

	int iLen =0 ;
	en = my_encrypt_with_pubkey(src, str_pub_key, iLen);
	printf("my_encrypt_with_pubkey return encrypt len:[%d]\n", iLen);

	de= my_decrypt_with_prikey(en, str_pri_key, iLen);
	printf("my_decrypt_with_prikey msg: %s\n", de);

	if(en != NULL) {
		free(en);
	}

	if(de != NULL) {
		free(de);
	}

    return 0;
}
```