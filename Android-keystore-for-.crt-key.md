# .CRT -> .JKS

`keytool -genkey -alias temp -keystore yourkeystore.jks -storepass Hello1`

`keytool -delete -alias temp -keystore yourkeystore.jks -storepass Hello1 `

`keytool -list -keystore yourkeystore.jks -storepass Hello1`

`keytool -import -alias alias -file cert_file.crt -keypass keypass -keystore yourkeystore.jks -storepass Hello1`

# .JKS -> .BKS

Download [https://sourceforge.net/projects/portecle/](https://sourceforge.net/projects/portecle/)

File > Open Keystore File... -> yourkeystore.jks

password: Hello1

Tools -> Change Keystore Type -> BKS

File -> Save Keystore As... -> yourkeystore.bks

Move to res/raw/