# deploy-microservices-k8s
E-Commerce microservices on kubernetes with HPA and persistent storage - project 5
Project 5 - Deploy Microservices on Kubernetes

- 3 Microservices: user-service (2 replicas), product-service (2 replicas), order-service (1 replica)
- Services: ClusterIP for user & order, NodePort for product-service
- HPA: product-service-hpa min 2 max 5 CPU 50%
- PV/PVC: order-pv 1Gi with order-pvc 500Mi
- All 5 pods Running, verified with kubectl get all

Repo: https://github.com/Shwetaa2003/deploy-microservices-k8s

##architechture
                    Internet
                        │
                  LoadBalancer/NodePort
                        │
          ┌─────────────┴─────────────┐
          │                           │
      User Service              Product Service
          │                           │
          └─────────────┬─────────────┘
                        │
                  Order Service
                        │
                Persistent Volume (PV)
                        │
               Persistent Volume Claim (PVC)
