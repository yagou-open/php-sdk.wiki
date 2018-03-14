### 生成RSA密钥


 
##### 1.  在linux系统使用openssl命令生成rsa密钥

```
openssl genrsa  -out yagou_test_privily.pem 2048
``` 

##### 2.  从生成好的密钥里面导出公钥
```
openssl rsa -in yagou_test_privily.pem -pubout -out yagou_test_public.pem
```

##### 3. 将rsa密钥转成java使用的pkcs8格式密钥
```
openssl pkcs8 -topk8 -in yagou_test_privily.pem -nocrypt -out yagou_test_privily_pkcs8.pem
```

>  然后将生成后的yagou_test_public.pem上传到雅购开放平台，目前需要联系技术在后台手动添加。