TIPS:
– Als het niet goed lukt altijd de foutmelding goed lezen, daar staat vrijwel altijd in waar en in welk file de fout staat die je op je scherm ziet. 

CURL probleem in XAMPP oplossen.
 
curl-error-60-ssl-certificate-unable-to-get-local-issuer-certificate


working solution:

Assuming On windows
XAMPP server
similar for other environment - download and extract for cacert.pem here (a clean file format/data)

https://gist.github.com/VersatilityWerks/5719158/download
put it here

C:\xampp\php\extras\ssl\cacert.pem

in your php.ini put this line in this section:

;;;;;;;;;;;;;;;;;;;;
; php.ini Options  ;
;;;;;;;;;;;;;;;;;;;;

[CURL]
curl.cainfo = "C:\xampp\php\extras\ssl\cacert.pem"


restart your webserver/apache
Problem solved!


