After creating the SSL to the domain we need to download the file from the domain SSL. 
we will get 3 file. 
__workativ_com.ca-bundle
__workativ_com.crt
__workativ_com.p7b

Creating the .PEM file from the .KEY and .crt
while creating ssl for the domain need to create csr [csr-generator](https://decoder.link/csr_generator) from this we will get .KEY file. 

Add the .crt+ .KEY = .pem

cat certs/xip.io.crt certs/xip.io.key \
    | tee certs/xip.io.pem

__workativ_com.ca-bundle This is the bundle file, it contain 3 certificates. in top this need to add the .PEM file content. 


