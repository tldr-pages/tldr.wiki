# Filtros


*  Descartar los codigos de error que aparecen (502|400|200) necesario opción -vE

cat access_log.2023.09.* | grep -i "unicaja" | grep -vE "POST (502|400|200)" | wc -l

*  Buscando si existia mas clientes

cat access_log.2023.09.* | grep -vi "once" | grep -vi "rci" | grep -vi "unicaja" | grep -vi "scaar"

* Comprobación de token de Unicaja estado 500 en apache-1way para ip únicas.

grep '0da3b92a-0183-376b-b1c9-060285ffee3c' ssl_access.log.2023.08.28 | grep 'POST 500' | awk '{print $4}' | sort -u | wc -l

* Comprobación de token de Unicaja estado 200 en apache-1way para ip únicas,

grep '0da3b92a-0183-376b-b1c9-060285ffee3c' ssl_access.log.2023.08.28 | grep 'POST 200' | awk '{print $4}' | sort -u | wc -l

* Comprobación de token de Unicaja estado 202 en apache-1way para ip únicas.

grep '0da3b92a-0183-376b-b1c9-060285ffee3c' ssl_access.log.2023.08.28 | grep 'POST 202' | awk '{print $4}' | sort -u

* Filtro que me muestre los token en vpn distintos al que ya se

cat ssl_access.log.2023.10.13 grep | grep -i "Bearer" | grep -vE "(1f0fa501-6d7b-3480-8832-e499e449b8d8)"
