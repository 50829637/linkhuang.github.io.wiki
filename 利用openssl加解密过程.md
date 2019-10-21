# 1、生成私钥
* openssl genrsa -out key.pem 1024
* -out 指定生成文件，此文件包含公钥和私钥两部分，所以即可以加密，也可以解密
* 1024 生成密钥的长度

# 2、提取PEM格式公钥
* openssl rsa -in key.pem -pubout -out pubkey.pem
* -in 指定输入的密钥文件
* -out 指定提取生成公钥的文件(PEM公钥格式)

# 3、提取PEM RSAPublicKey格式公钥
* openssl rsa -in key.pem -RSAPublicKey_out -out pubkey.pem
* -in 指定输入的密钥文件
* -out 指定提取生成公钥的文件(PEM RSAPublicKey格式)

# 4、公钥加密文件
* openssl rsautl -encrypt -in input.file -inkey pubkey.pem -pubin -out output.file
* -in 指定被加密的文件
* -inkey 指定加密公钥文件
* -pubin 表面是用纯公钥文件加密
* -out 指定加密后的文件

# 5、私钥解密文件
* openssl rsautl -decrypt -in input.file -inkey key.pem -out output.file
* -in 指定需要解密的文件
* -inkey 指定私钥文件
* -out 指定解密后的文件

# 6、RSA系列函数
* //初始化一个RSA结构
* RSA * RSA_new(void);
  
* //释放一个RSA结构
* voidRSA_free(RSA *rsa);
 
* //RSA私钥产生函数
* //产生一个模为num位的密钥对，e为公开的加密指数，一般为65537（0x10001）
* RSA *RSA_generate_key(intnum, unsigned longe,void(*callback)(int,int,void*),void*cb_arg);
 
* //判断位数函数, 返回RSA模的位数
* intRSA_size(constRSA *rsa);
 
* //测试p、q是否为素数
* intRSA_check_key(RSA *rsa);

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
* > `int RSA_private_decrypt(int flen, unsigned char*from, unsigned char*to, RSA *rsa, int padding);`
* > `参数说明：`
* >     `flen: 要解密的信息长度`
* >     `from: 要解密的信息`
* >     `to: 解密后的信息`
* >     `padding: 采取的解密方案`

