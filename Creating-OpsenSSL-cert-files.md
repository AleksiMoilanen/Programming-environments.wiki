## Generate new Private Key and CSR files

`openssl req -newkey rsa:2048 -nodes -keyout server_key_file.key -out server_CSR_file.csr -config config_file.conf`

## Generate a Self-Signed Certificate from an Existing Private Key and CSR

`x509 -signkey server_key_file.key -in server_CSR_file.csr -req -days 3650 -out server_certificate_file.crt`