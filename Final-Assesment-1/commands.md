kubectl create secret generic web-secret \
  --from-literal=DB_PASSWORD=s3cur3pass


kubectl exec -it customer-portal-868cfdfb6f-f2x6n -- env | grep -E "APP_ENV|DB_PASSWORD"