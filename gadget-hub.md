gadget-hub/

├── backend/                              # Spring Boot microservices (multi-module or separate folders)

│   ├── service-registry/                 # Eureka Server

│   │   ├── src/main/java/com/gadgethub/serviceregistry/

│   │   ├── src/main/resources/

│   │   └── pom.xml

│   ├── api-gateway/                      # Spring Cloud Gateway + JWT security

│   │   ├── src/main/java/com/gadgethub/apigateway/

│   │   ├── src/main/resources/

│   │   └── pom.xml

│   ├── user-service/                     # Authentication, profiles, roles

│   │   ├── src/main/java/com/gadgethub/userservice/

│   │   ├── src/main/resources/

│   │   └── pom.xml

│   ├── product-service/                  # Gadget catalog, inventory, search

│   │   ├── src/main/java/com/gadgethub/productservice/

│   │   ├── src/main/resources/

│   │   └── pom.xml

│   ├── cart-service/                     # Shopping cart (can use Redis later)

│   │   ├── src/main/java/com/gadgethub/cartservice/

│   │   ├── src/main/resources/

│   │   └── pom.xml

│   ├── order-service/                    # Orders, status tracking

│   │   ├── src/main/java/com/gadgethub/orderservice/

│   │   ├── src/main/resources/

│   │   └── pom.xml

│   ├── payment-service/                  # Payment processing (simulation / Stripe)

│   │   ├── src/main/java/com/gadgethub/paymentservice/

│   │   ├── src/main/resources/

│   │   └── pom.xml

│   └── pom.xml                           # Optional parent POM (multi-module Maven)

│

├── frontend/                             # React + Vite (or CRA)

│   ├── public/

│   ├── src/

│   │   ├── assets/                       # images, icons

│   │   ├── components/                   # reusable: Navbar, ProductCard, CartItem, etc.

│   │   ├── contexts/                     # AuthContext, CartContext

│   │   ├── hooks/                        # useAuth, useCart, useRole

│   │   ├── pages/                        # Home, ProductDetail, Cart, Checkout, Orders, Profile, Admin/\*

│   │   ├── routes/                       # AppRoutes.jsx with protected routes

│   │   ├── services/                     # api.js (axios instance + interceptors)

│   │   ├── utils/                        # authUtils, roleGuards, constants

│   │   ├── App.jsx

│   │   └── main.jsx

│   ├── .env

│   ├── .env.example

│   ├── package.json

│   ├── vite.config.js

│   └── README.md

│

├── infrastructure/                       # Everything cloud \& DevOps related

│   ├── terraform/

│   │   ├── environments/

│   │   │   ├── dev/

│   │   │   │   ├── main.tf

│   │   │   │   ├── variables.tf

│   │   │   │   ├── terraform.tfvars

│   │   │   │   └── backend.tf            # S3 backend for state

│   │   │   └── prod/

│   │   │       └── ... (same structure)

│   │   ├── modules/

│   │   │   ├── vpc/

│   │   │   ├── eks/

│   │   │   ├── rds/

│   │   │   ├── s3/

│   │   │   ├── ecr/

│   │   │   ├── iam/

│   │   │   └── security-groups/

│   │   ├── main.tf                       # root module calling child modules

│   │   ├── variables.tf

│   │   ├── outputs.tf

│   │   ├── provider.tf

│   │   └── versions.tf

│   │

│   ├── ansible/

│   │   ├── inventory/

│   │   │   ├── aws\_ec2.yml               # dynamic inventory plugin

│   │   │   └── hosts                     # static fallback

│   │   ├── group\_vars/

│   │   │   └── all.yml

│   │   ├── roles/

│   │   │   ├── common/

│   │   │   ├── docker/

│   │   │   ├── jenkins-agent/

│   │   │   └── app-config/

│   │   ├── playbooks/

│   │   │   ├── setup-jenkins.yml

│   │   │   ├── configure-nodes.yml

│   │   │   └── deploy-application.yml

│   │   └── ansible.cfg

│   │

│   ├── kubernetes/

│   │   ├── base/                         # kustomize base

│   │   ├── overlays/

│   │   │   ├── dev/

│   │   │   └── prod/

│   │   ├── charts/                       # Helm charts (recommended for production-grade)

│   │   │   ├── gadgethub-api-gateway/

│   │   │   ├── gadgethub-user-service/

│   │   │   └── ... (one per microservice)

│   │   ├── manifests/                    # raw YAML if not using Helm

│   │   │   ├── namespace.yaml

│   │   │   ├── ingress.yaml              # ALB Ingress

│   │   │   └── hpa/                      # Horizontal Pod Autoscalers

│   │   └── kustomization.yaml

│   │

│   ├── jenkins/

│   │   ├── Jenkinsfile                   # main pipeline (multi-branch capable)

│   │   ├── pipelines/

│   │   │   ├── backend-pipeline.groovy

│   │   │   ├── frontend-pipeline.groovy

│   │   │   └── infrastructure-pipeline.groovy

│   │   └── shared-libraries/             # optional Jenkins shared library

│   │

│   └── sonarqube/

│       ├── sonar-project.properties      # template for services

│       └── quality-profile.xml           # custom quality gates (optional export)

│

├── docker/

│   ├── backend/                          # per-service Dockerfiles if needed

│   │   ├── user-service/Dockerfile

│   │   └── ... 

│   ├── frontend/Dockerfile

│   └── nginx/                            # reverse proxy / local testing

│       └── nginx.conf

│

├── docker-compose.yml                    # local development stack (all services + DBs)

├── docker-compose.prod.yml               # reference for prod-like local testing

├── .gitignore

├── .dockerignore

├── README.md                             # must contain: architecture diagram (mermaid/draw.io), setup steps, AWS costs warning, demo flow

├── LICENSE

└── .github/                              # Optional – GitHub Actions fallback or documentation

&nbsp;   └── workflows/

&nbsp;       └── ci-validation.yml             # optional fast PR check (lint, test, sonar)















**Working Requirements – GadgetHub**

Backend:

Microservices-based architecture with Spring Boot

Microservices:



Service Registry:-

Eureka Server for service discovery

API Gateway

Spring Cloud Gateway

Routes all external requests to internal microservices

JWT-based authentication \& authorization (token validation + role checks)



User Service:-

Handles user registration, login (JWT issuance), logout, password reset

Profile management (view/update personal information, address, etc.)

Role assignment \& management



Product Service:-

Manages gadget/electronics catalog

CRUD operations on products (name, brand, price, specifications, images, stock quantity, categories)

Product search, filtering, sorting

Inventory management (stock deduction on order placement)



Cart Service:-

Manages shopping cart per user

Add / remove / update quantity of products

Calculate subtotal, taxes, discounts

Wishlist functionality (add/remove products to favorites)



Order Service:-

Handles order creation from cart

Order history and status tracking (PLACED, CONFIRMED, SHIPPED, DELIVERED, CANCELLED, RETURNED)

Order details (items, quantities, prices, shipping address, payment status)



Payment Service:-

Payment initiation \& status management

Payment simulation / integration point (Stripe, Razorpay, PayU, etc. in future)

Record payment attempts, success/failure, transaction IDs

Triggers order status update on successful payment



**Technology Stack:**



Spring Boot

Java

Maven (build tool)

Spring Cloud 

Spring Security + JWT (jjwt or similar library)

Spring Data JPA + Hibernate

MySQL / PostgreSQL databases

Docker for containerization

Kubernetes (EKS) for production deployment

Terraform for infrastructure provisioning

Ansible for configuration management

Jenkins for CI/CD pipeline

SonarQube for static code analysis \& quality gates





**Databases:**

Separate databases (recommended pattern for microservices independence):



userdb          → User Service

productdb       → Product Service

cartdb          → Cart Service

orderdb         → Order Service

paymentdb       → Payment Service





**Communication \& Routing:**

All microservices register with Eureka Server

All external client requests go through API Gateway at:

http://localhost:8080 (local)

or domain-based URL in production

Inter-service communication:

Synchronous → via REST through API Gateway (preferred for simplicity)

or direct via Eureka service discovery (feign client)

Asynchronous (future-ready) → Kafka / RabbitMQ for events (order placed → update inventory, send email)



**Authentication \& Authorization:**

JWT-based authentication

Tokens contain: user ID, username, roles, issued/expiry time

Role-based access control using Spring Security @PreAuthorize or method security





