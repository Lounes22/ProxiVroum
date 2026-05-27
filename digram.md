# Architecture

## Clean Architecture

```mermaid
graph TD
    subgraph "Infrastructure Layer (Frameworks & Drivers)"
        WebAPI[API REST / Controllers]
        DB[(Base de données - SQL/NoSQL)]
        ExternalPayment[Prestataire PCI-DSS : Stripe/Adyen]
    end

    subgraph "Interface Adapters Layer (Gateways/Presenters)"
        RideRepositoryAdapter[Ride Repository Implementation]
        PaymentGatewayAdapter[Payment API Gateway]
        SearchEngine[Search Engine Adapter]
    end

    subgraph "Application Business Rules (Use Cases)"
        UC1[US1: PublishRideUseCase]
        UC2[US2: SearchRideUseCase]
        UC3[US3: ProcessPaymentUseCase]
        UC4[RGPD: DeleteUserDataUseCase]
    end

    subgraph "Enterprise Business Rules (Entities)"
        RideEntity[Entity: Ride]
        UserEntity[Entity: User/Profile]
        BookingEntity[Entity: Booking]
    end

    %% Flow de dépendances (pointent vers l'intérieur)
    WebAPI --> UC1
    WebAPI --> UC2
    WebAPI --> UC3
    
    UC1 --> RideEntity
    UC2 --> RideEntity
    UC3 --> BookingEntity
    UC4 --> UserEntity

    %% Inversion de dépendance pour l'infrastructure
    UC1 --> RideRepositoryAdapter
    UC2 --> SearchEngine
    UC3 --> PaymentGatewayAdapter
    UC4 --> RideRepositoryAdapter

    RideRepositoryAdapter --> DB
    SearchEngine --> DB
    PaymentGatewayAdapter -.-> ExternalPayment
    ```