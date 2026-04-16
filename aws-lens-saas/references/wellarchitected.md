# Aws-Lens-Saas - Wellarchitected

**Pages:** 34

---

## Region selection - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/region-selection.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## Tenant-Aware Operations - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/tenant-aware-operations.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## Definition

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/sus-definition.md

Optimize workload placement, and optimize your architecture for user, software, data, hardware, and development and deployment patterns to increase energy efficiency. Each of these areas represents opportunities to employ best practices to reduce the sustainability impact of your cloud workload by maximizing utilization, and minimizing waste and the total resources deployed and powered to support your workload.

---

## Data patterns

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/data-patterns.md

There are no sustainability practices unique to SaaS applications.

---

## Tenant Activity and Consumption - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/tenant-activity-and-consumption.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## Amazon EKS SaaS

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/amazon-eks-saas.md

For many SaaS providers, the profile of Amazon Elastic Kubernetes Service (Amazon EKS) represents a good fit with their microservices development and architectural goals. It provides a way to build and deploy multi-tenant microservices that can help them realize their agility, scale, cost, and operational goals without requiring a complete shift in their development tooling and mindset. The rich community of Kubernetes tools and solutions also offers SaaS developers a range of different options for building, managing, securing, and operating their SaaS environments.

For container-based environments, much of the architecture is focused on how to successfully ensure that we’re preventing cross-tenant access. While there can be a temptation to allow tenants to share containers, this presumes that tenants would be comfortable with a notion of soft multi-tenancy. For most SaaS environments, though, the isolation requirements demand a more robust implementation of isolation.

These isolation factors can have a significant impact on the architectural model that gets built with Amazon EKS. The general guidance for building SaaS architectures with Amazon EKS is to prevent any sharing of containers across tenants. While this adds complexity to the footprint of the architecture, it addresses the fundamental need to ensure that we have created an isolation model that will address the domain, compliance, and regulatory needs of multi-tenant customers.

Let’s look at a sample architecture to see the fundamental elements of a SaaS Amazon EKS environment. Since there are lots of moving parts to this solution, let’s start by looking at the shared services that are used to support the core, horizontal concepts that span all of our tenants (shown in Figure 4).

First, you’ll notice that we have the foundational elements that are part of any highly available, highly scalable AWS architecture. The environment includes a VPC that consists of three Availability Zones. Routing of inbound traffic from tenants is managed by Amazon Route 53, which is configured to direct incoming application requests to the endpoint defined by our NGINX ingress controller. The controller enables selected routing within our Amazon EKS cluster that is essential to the multi-tenant routing that you’ll see below.

![\[Multi-tenant AWS architecture with VPC across 3 availability zones, showing public and private subnets.\]](http://docs.aws.amazon.com/wellarchitected/latest/saas-lens/images/image5.png)

The services running in the Amazon EKS cluster represent a sampling of a few of the common services that are typically part of a SaaS environment. Registration is used to orchestrate the onboarding of new tenants. Tenant management manages the state and attributes of all the tenants in the system, storing this data in an Amazon DynamoDB table. User management provides the basic operations to add, delete, enable, disable, and update tenants. The identities it manages are stored in Amazon Cognito. AWS CodePipeline is also included to represent the tooling that is used to provision each new tenant that is onboarded to the system.

This architecture only represents the foundational elements of our SaaS environment. We now need to look at what it means to introduce tenants into this environment. Given the isolation considerations described previously, our Amazon EKS environment will create separate namespaces for each tenant and secure those namespaces to ensure that we have a robust tenant isolation model.

![\[Multi-zone VPC architecture with public and private subnets, NAT gateways, and tenant namespaces for Order and Product.\]](http://docs.aws.amazon.com/wellarchitected/latest/saas-lens/images/image6.png)

The diagram in Figure 5 provides a view of these namespaces within our SaaS architecture. On the surface, this architecture looks very much like the previous baseline diagram. The key difference is that we’ve deployed the services that are part of our application into separate namespaces. In this example, there are two tenants with distinct namespaces. Within each, we have deployed some sample services (Order and Product).

Each of the tenant namespaces are provisioned by the registration service that is shown above. This would use continuous delivery services (like AWS CodePipeline) to kick-off a pipeline that creates the namespace, deploys the services, creates tenant resources (databases, etc.), and configures the routing. This is where the ingress controller comes into play. Each provisioned namespace creates a separate ingress resource for each of the microservices in that namespace. This enables tenant traffic to be routed to the appropriate tenant namespace.

While namespaces allow you to have clear boundaries between the tenant resources in your Amazon EKS cluster, these namespaces are more of a grouping construct. The namespace alone does not ensure that your tenant loads are protected from cross-tenant access.

To enhance the isolation story of our Amazon EKS environment, we’ll need to introduce different security constructs that can restrict the access of any tenant running in a given namespace. The diagram in Figure 6 provides a high-level illustration of an approach you can take to control the experience of each tenant.

![\[Diagram showing tenant isolation in Amazon EKS with separate namespaces and security policies.\]](http://docs.aws.amazon.com/wellarchitected/latest/saas-lens/images/image7.jpeg)

There are two specific constructs introduced here. At the namespace level, you’ll see that we have created separate pod security policies. These are native Kubernetes networking security policies that can be attached to a policy. In this example, these policies are used to limit network traffic between tenant namespaces. This represents a coarse-grained way to prevent one tenant from accessing the compute resources of another tenant.

In addition to securing the namespaces, you also must ensure that the resources accessed by the services running in a namespace are restricted. In this example, we have two examples of isolation. The Order microservice uses a table per tenant model (silo) and has IAM policies that restrict access to a specific tenant. The Product microservice uses a pooled model where tenant data is comingled and relies on an IAM policy that’s applied to each item to restrict tenant access.

---

## Software and architecture patterns - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/software-and-architecture-patterns.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## Tenant Activity and Consumption

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/tenant-activity-and-consumption.md

**Contents:**
- Metering and Billing

Tenant Activity and Consumption

In multi-tenant SaaS environments, it’s important to have visibility into how tenants are using your application and imposing load on your system’s architecture. Tracking this information at the tenant level allows you to assess your system’s ability to effectively scale and support the constantly evolving workloads being placed on your environment. The metrics and insights that are collected from a SaaS system are frequently referred to as tenant activity and consumption.

Metering and Billing

SaaS products are often sold in a pay-as-you-go model where the cost of a product is determined based on the consumption profile of a customer. This model allows customers to have a pricing model that is more tightly coupled to the value and load they are placing on a SaaS system. In this mode, SaaS providers will define and introduce metering mechanism that will measure consumption. This metering data is typically sent to a billing system that aggregates the billing information and generates a bill. Consumption-based pricing represents one model for pricing that can be combined with additional pricing strategies (subscription, for example).

---

## Development and deployment patterns - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/development-and-deployment-patterns.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## Software and architecture patterns

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/software-and-architecture-patterns.md

Software and architecture patterns

| SaaS SUS 1: How do you use deployment models (silo, bridge, pool) to align tenant consumption with resource utilization? | | --- | |   |

SaaS applications can be built using a variety of different architectural models. Regulatory, competitive, strategic, cost efficiency, and market considerations all influence the shape of your SaaS architecture. At the same time, there are strategies and patterns that can be applied when defining the footprint of the components within a SaaS application. These patterns—silo, bridge, and pool—can be applied in combinations to enable the most efficient consumption of infrastructure resources.

** AWS services recommendation:**

---

## Development and deployment patterns

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/development-and-deployment-patterns.md

Development and deployment patterns

There are no sustainability practices unique to SaaS applications.

---

## SaaS Lens - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.md

**Contents:**
- Introduction
- Lens availability

Abstract and introduction

Publication date: **April 4, 2023** ([Document revisions](document-revisions.md))

This paper describes the SaaS Lens for the **AWS Well-Architected Framework**, which enables customers to review and improve their cloud-based architectures and better understand the business impact of their design decisions. We address general design principles as well as specific best practices and guidance in five conceptual areas that we define as the pillars of the Well-Architected Framework.

The [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) helps you understand the pros and cons of decisions you make while building systems on AWS. By using the Framework you will learn architectural best practices for designing and operating reliable, secure, efficient, and cost-effective systems in the cloud. It provides a way for you to consistently measure your architectures against best practices and identify areas for improvement. We believe that having well-architected systems greatly increases the likelihood of business success.

In this “Lens” we focus on how to design, deploy, and architect your multi-tenant software as a service (SaaS) application workloads in the AWS Cloud. For brevity, we have only covered details from the Well-Architected Framework that are specific to SaaS workloads. You should still consider best practices and questions that have not been included in this document when designing your architecture. We recommend that you read the [AWS Well-Architected Framework whitepaper](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html).

This document is intended for those in technology roles, such as chief technology officers (CTOs), architects, developers, and operations team members. After reading this document, you will understand AWS best practices and strategies to use when designing architectures for SaaS applications.

The SaaS Lens is available as an AWS-official lens in the [Lens Catalog](https://docs.aws.amazon.com/wellarchitected/latest/userguide/lens-catalog.html) of the [AWS Well-Architected Tool](https://docs.aws.amazon.com/wellarchitected/latest/userguide/intro.html).

To get started, follow the steps in [Adding a lens to a workload](https://docs.aws.amazon.com/wellarchitected/latest/userguide/lenses-add.html) and select the **SaaS Lens**.

---

## Serverless SaaS

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/serverless-saas.md

The move to a SaaS delivery model is accompanied by a desire to maximize cost and operational efficiency. This can be especially challenging in a multi-tenant environment where the activity of tenants can be difficult to predict. Finding a mix of scaling strategies that align tenant activity with the actual consumption of resources can be elusive. The strategy that works today might not work tomorrow.

These attributes make SaaS a compelling fit for a serverless model. By removing the notion of servers from your SaaS architecture, organizations are able to rely on managed services to scale and deliver the precise amount of resources your application consumes. This simplifies the architecture and operational footprint of your application, removing the need to continually chase and manage scaling policies. This also reduces the operational overhead and complexity, pushing more of operational responsibility to managed services.

AWS offers a range of services that can be used to implement a serverless SaaS solution. The diagram in Figure 1 provides an example of a serverless architecture.

![\[Serverless SaaS architecture\]](http://docs.aws.amazon.com/wellarchitected/latest/saas-lens/images/image2.png)

Here you’ll see that the moving parts of a Serverless SaaS architecture aren’t all that different than a classic serverless web application architecture. On the left of this diagram, you see that we have our web application hosted and served from an Amazon S3 bucket (presumably using one of the modern client frameworks like React, Angular, etc.).

In this architecture, the application is leveraging Amazon Cognito as our SaaS identity provider. The authentication experience here yields a token that includes our SaaS context that is conveyed via a JSON Web Token (JWT). This token is then injected into our interactions with all downstream application services.

The interaction with our serverless application microservices is orchestrated by the Amazon API Gateway. The gateway plays multiple roles here. It validates incoming tenant tokens (via a Lambda authorizer), it maps each tenant’s requests to microservices, and it can be used to manage the SLAs of different tenant tiers (via usage plans).

You’ll also see that we’ve represented a series of microservices here that are placeholders for the various services that would implement the multi-tenant IP of your SaaS application. Each microservice here is composed from one or more Lambda functions that implement the contract of your microservice. In alignment with microservices best practices, these services also encapsulate the data that they manage. These services rely on the incoming JWT token to acquire and apply tenant context wherever it is needed.

We’ve also shown storage here for each microservice. To conform to microservice best practices, each microservice owns the resources that it manages. A database, for example, cannot be shared by two microservices. SaaS also adds a wrinkle here, since the multi-tenant representation of data can change on a service-by-service basis. One service may have separate databases for each tenant (silo) while another might comingle the data in the same table (pool). The storage choices you make here are meant to be driven by compliance, noisy neighbor, isolation, and performance considerations.

Finally, on the right-hand side of this diagram, you’ll see a series of shared services. These services deliver all the functionality that is shared by all of the tenants that are running in the left-hand side of the diagram. These services represent common services that are typically built as separate microservices that are needed to onboard, manage, and operate tenants.

More information on general serverless well-architected best practices can be found in the [Serverless Applications Lens whitepaper](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html).

Each SaaS architecture must also consider how it will prevent tenants from accessing the resources of another tenant. Some wonder about the need to isolate tenants with AWS Lambda since, by design, only one tenant can ever be running a Lambda function at a given moment in time. While this is true, our isolation must also consider ensuring that a tenant running a function is not accessing other resources that might belong to another tenant.

For SaaS providers, there are two basic approaches to implementing isolation in a serverless SaaS environment. This first option follows the silo pattern, deploying a separate set of Lambda functions for each tenant. With this model, you’ll define an execution role for each tenant and deploy separate functions for each tenant with their execution role. This execution role will define which resources are accessible to a given tenant. You might, for example, deploy a collection of premium tier tenants in this model. However, this can be difficult to manage and may come up against account limits (depending on how many tenants your system supports).

The other option here aligns more with the pool model. Here, functions are deployed with an execution role that has a scope that’s broad enough to accepts calls from all tenants. In this mode, you must apply isolation scoping at runtime in the implementation of your multi-tenant functions. The diagram in Figure 2 provides an example of how this would be addressed.

![\[Multi-tenant architecture diagram showing isolation context, AWS Lambda, and IAM integration.\]](http://docs.aws.amazon.com/wellarchitected/latest/saas-lens/images/image3.png)

In this example, you’ll see that we have three tenants accessing a set of Lambda functions. Because these functions are being shared, they are deployed with an execution role that covers all tenants. Within the implementation of these functions, our code will use the context of the current tenant (supplied via a JWT) to acquire a new set of tenant-scoped credentials from AWS Security Token Service (AWS STS). Once we have these credentials, they can be used to access resources with tenant context. In this example, we’re using these scoped credentials to access storage.

It’s important to note that this model does push part of the isolation model into the code of your Lambda functions. There are techniques (function wrappers, for example) that can introduce this concept outside the view of developers. The details of acquiring these credentials can also be moved to a Lambda layer to make this a more seamless, centrally managed construct.

One of our goals with any SaaS architecture is to limit developer awareness of tenant details. In serverless SaaS environments, you can use Lambda layers as a way to create shared code that can implement multi-tenant policies outside the view of developers.

The diagram in Figure 3 provides an example of how Lambda layers can be used to address these multi-tenant concepts. Here you’ll see that we have two separate microservices (Product and Order) that have a need to publish log and metrics data. The key detail here is that both services need to inject tenant context into their log messages and metric events. However, it would be less than ideal to have each service implementing these policies on their own. Instead, we’ve introduced a layer that includes code that manages the publishing of this data.

![\[alt text not found\]](http://docs.aws.amazon.com/wellarchitected/latest/saas-lens/images/image4.png)

You’ll notice that our layer includes logging and metrics helpers that accept a JWT token. This allows each microservice to simply call these functions and supply the token without any concern for which tenant they are working with. Then, within the layer, the code uses the JWT token to resolve the tenant context and inject it into the log messages and metric events.

This is just a snippet of how layers can be applied to hide tenant context. The real value is that the policies and mechanisms for injecting tenant context are completely removed from the developer experience. They’re also updated, versioned, and deployed separately. This allows these policies to be more centrally managed in your environment without introducing separate microservices that could add latency and create bottlenecks.

---

## Data patterns - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/data-patterns.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## Silo, Pool, and Bridge Models - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/silo-pool-and-bridge-models.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## Document revisions - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/document-revisions.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## Serverless SaaS - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/serverless-saas.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## Resources - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/sus-resources.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## Tenant-Aware Operations

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/tenant-aware-operations.md

Tenant-Aware Operations

The operations experience for SaaS environments introduces the need for additional mechanisms and tooling that can be used to create tenant-aware insights into the activity and consumption patterns of individual tenants and tiers. The idea here is that SaaS providers need to be able to view system activity and health through the lens of individual tenants and tenant tiers. This is essential to diagnosing and evaluating the trends and patterns of activity and consumption for individual tenants.

---

## Region selection

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/region-selection.md

There are no sustainability practices unique to SaaS applications.

---

## Definition - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/sus-definition.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## User behavior patterns - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/user-behavior-patterns.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## Best practices - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/sus-best-practices.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## Sustainability pillar - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/sustainability.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## Document revisions

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/document-revisions.md

Document revisionsMinor update

Corrected numbering of questions to match the SaaS Lens in the AWS Well-Architected Tool.Minor update

Figure 28 corrected.Minor update

Figure corrected for clarity.Initial publication

SaaS Lens first published.

To be notified about updates to this whitepaper, subscribe to the RSS feed.

| Change | Description | Date | | --- |--- |--- | | [Major update](sustainability.md) | Guidance for sustainability was added. | April 4, 2023 | | [Minor update](#document-revisions) | Corrected numbering of questions to match the SaaS Lens in the AWS Well-Architected Tool. | September 23, 2022 | | [Minor update](#document-revisions) | Figure 28 corrected. | August 1, 2022 | | [Minor update](#document-revisions) | Figure corrected for clarity. | December 11, 2020 | | [Initial publication](#document-revisions) | SaaS Lens first published. | December 3, 2020 |

---

## Hardware patterns - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/hardware-patterns.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## Hardware patterns

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/hardware-patterns.md

| SaaS SUS 2: How do you maximize the value from the resources that the SaaS environment consumes? | | --- | |   |

SaaS, by its nature, tries to promote the sharing of infrastructure across tenants to maximize efficiency and economies of scale. SaaS providers should continually evaluate their opportunities to maximize infrastructure sharing to promote reduced energy consumption. SaaS providers should have an iterative improvement process that allows them to identify opportunities to limit excess resource consumption.

** AWS services recommendation:**

---

## Sustainability pillar

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/sustainability.md

SustainabilityMajor update

Guidance for sustainability was added.

The sustainability pillar focuses on the long-term environmental impacts of SaaS products. This pillar helps organizations design and operate their SaaS products in a way that minimizes their environmental footprint: Reducing energy consumption and increasing efficiency across all components of a workload by maximizing the benefits from the provisioned resources and minimizing the total resources required. It helps organizations understand the trade-offs involved in various design and operational decisions and make informed choices that align with their values and long-term business goals. By considering sustainability from the beginning, organizations can create SaaS products that not only meet the needs of their customers but also contribute to a more sustainable future.

](sus-definition.md)

](sus-best-practices.md)

Optimize workload placement, and optimize your architecture for user, software, data, hardware, and development and deployment patterns to increase energy efficiency. Each of these areas represents opportunities to employ best practices to reduce the sustainability impact of your cloud workload by maximizing utilization, and minimizing waste and the total resources deployed and powered to support your workload.

There are six best practice areas for sustainability in the cloud:

](region-selection.md)

](user-behavior-patterns.md)

](software-and-architecture-patterns.md)

](hardware-patterns.md)

](development-and-deployment-patterns.md)

Unlike the other pillars, the numbering of the sustainability best practices indicates the estimated complexity of implementing that best practice. We recommend that you consider this order when planning your sustainability improvement plan.

There are no sustainability practices unique to SaaS applications.

User behavior patterns

| SaaS SUS 3: Do you have a tenant off-boarding plan for inactive tenants? How do you decommission tenant resources that are not being used to limit or prevent waste? | | --- | |   |

Each tenant in the SaaS solution has a footprint that includes infrastructure resources such as compute, storage, and relevant data. When a tenant decides to off-board (stop using the SaaS solution), the respective tenant’s footprint should be decommissioned when there is no expectation that the tenant is likely to be re-activated. The faster unused resources can be decommissioned (such as by automating the process), the lower the impact, as decommissioned resources equate to energy saved. Since this process involves data archiving or deletion, it should be described as part of the service level agreement (SLA).

** AWS services recommendation:**

| SaaS SUS 4: How do you provide per-tenant footprint visibility (such as resource utilization and carbon emission data) in your SaaS environment? | | --- | |   |

Reflecting the consumption level per tenant creates awareness, visibility into the SaaS solutions’ customers sustainability footprint, and improvement process.

** AWS services recommendation:**

Software and architecture patterns

| SaaS SUS 1: How do you use deployment models (silo, bridge, pool) to align tenant consumption with resource utilization? | | --- | |   |

SaaS applications can be built using a variety of different architectural models. Regulatory, competitive, strategic, cost efficiency, and market considerations all influence the shape of your SaaS architecture. At the same time, there are strategies and patterns that can be applied when defining the footprint of the components within a SaaS application. These patterns—silo, bridge, and pool—can be applied in combinations to enable the most efficient consumption of infrastructure resources.

** AWS services recommendation:**

There are no sustainability practices unique to SaaS applications.

| SaaS SUS 2: How do you maximize the value from the resources that the SaaS environment consumes? | | --- | |   |

SaaS, by its nature, tries to promote the sharing of infrastructure across tenants to maximize efficiency and economies of scale. SaaS providers should continually evaluate their opportunities to maximize infrastructure sharing to promote reduced energy consumption. SaaS providers should have an iterative improvement process that allows them to identify opportunities to limit excess resource consumption.

** AWS services recommendation:**

Development and deployment patterns

There are no sustainability practices unique to SaaS applications.

Refer to the following resources to learn more about AWS best practices for sustainability.

**Documentation and blogs**

---

## Amazon EKS SaaS - SaaS Lens

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/amazon-eks-saas.html

Thanks for letting us know we're doing a good job!

If you've got a moment, please tell us what we did right so we can do more of it.

---

## Silo, Pool, and Bridge Models

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/silo-pool-and-bridge-models.md

Silo, Pool, and Bridge Models

SaaS applications can be built with a variety of different architectural models. Regulatory, competitive, strategic, cost efficiency, and market considerations all have some influence on the shape of your SaaS architecture. At the same time, there are strategies and patterns that are applied when defining the footprint of a SaaS application. These patterns fall into one of three categories—silo, bridge, and pool.

The **silo model** refers to an architecture where tenants are provided dedicated resources. Imagine, for example, as SaaS environment where each tenant of your system has a fully independent infrastructure stack. Or, perhaps each tenant of your system has a separate database. When some or all of a tenant’s resources are deployed in this dedicated fashion, we refer to this as a silo model. It’s important to note that—even though the silo has dedicated resources—a silo environment still relies on a shared identity, onboarding, and operational experience where all tenants are managed and deployed via a shared construct. This differentiates SaaS from a managed service model where customers might be running separate versions of your product with separate onboarding, management, and operational experiences.

In contrast, the **pool model** of SaaS refers to a scenario where tenants share resources. This is the more classic notion of multi-tenancy where tenants rely on shared, scalable infrastructure to achieve economies of scale, manageability, agility, and so on. These shared resources can apply to some or all of the elements of your SaaS architecture, including compute, storage, messaging, etc.

The final pattern is the **bridge model**. *Bridge* is meant to acknowledge the reality that SaaS businesses aren’t always exclusively silo or pool. Instead, many systems have a mixed mode where some of the system is implemented in a silo model and some is in a pooled model. For example, some microservices in your architecture might be implemented with silo and others might use pool. The regulatory profile of a service’s data and its noisy neighbor attributes might steer a microservice to a silo model. Meanwhile the agility, access patterns, and cost profile of another microservice could tip it toward a pool model.

---

## User behavior patterns

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/user-behavior-patterns.md

User behavior patterns

| SaaS SUS 3: Do you have a tenant off-boarding plan for inactive tenants? How do you decommission tenant resources that are not being used to limit or prevent waste? | | --- | |   |

Each tenant in the SaaS solution has a footprint that includes infrastructure resources such as compute, storage, and relevant data. When a tenant decides to off-board (stop using the SaaS solution), the respective tenant’s footprint should be decommissioned when there is no expectation that the tenant is likely to be re-activated. The faster unused resources can be decommissioned (such as by automating the process), the lower the impact, as decommissioned resources equate to energy saved. Since this process involves data archiving or deletion, it should be described as part of the service level agreement (SLA).

** AWS services recommendation:**

| SaaS SUS 4: How do you provide per-tenant footprint visibility (such as resource utilization and carbon emission data) in your SaaS environment? | | --- | |   |

Reflecting the consumption level per tenant creates awareness, visibility into the SaaS solutions’ customers sustainability footprint, and improvement process.

** AWS services recommendation:**

---

## Best practices

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/sus-best-practices.md

There are six best practice areas for sustainability in the cloud:

](region-selection.md)

](user-behavior-patterns.md)

](software-and-architecture-patterns.md)

](hardware-patterns.md)

](development-and-deployment-patterns.md)

Unlike the other pillars, the numbering of the sustainability best practices indicates the estimated complexity of implementing that best practice. We recommend that you consider this order when planning your sustainability improvement plan.

There are no sustainability practices unique to SaaS applications.

User behavior patterns

| SaaS SUS 3: Do you have a tenant off-boarding plan for inactive tenants? How do you decommission tenant resources that are not being used to limit or prevent waste? | | --- | |   |

Each tenant in the SaaS solution has a footprint that includes infrastructure resources such as compute, storage, and relevant data. When a tenant decides to off-board (stop using the SaaS solution), the respective tenant’s footprint should be decommissioned when there is no expectation that the tenant is likely to be re-activated. The faster unused resources can be decommissioned (such as by automating the process), the lower the impact, as decommissioned resources equate to energy saved. Since this process involves data archiving or deletion, it should be described as part of the service level agreement (SLA).

** AWS services recommendation:**

| SaaS SUS 4: How do you provide per-tenant footprint visibility (such as resource utilization and carbon emission data) in your SaaS environment? | | --- | |   |

Reflecting the consumption level per tenant creates awareness, visibility into the SaaS solutions’ customers sustainability footprint, and improvement process.

** AWS services recommendation:**

Software and architecture patterns

| SaaS SUS 1: How do you use deployment models (silo, bridge, pool) to align tenant consumption with resource utilization? | | --- | |   |

SaaS applications can be built using a variety of different architectural models. Regulatory, competitive, strategic, cost efficiency, and market considerations all influence the shape of your SaaS architecture. At the same time, there are strategies and patterns that can be applied when defining the footprint of the components within a SaaS application. These patterns—silo, bridge, and pool—can be applied in combinations to enable the most efficient consumption of infrastructure resources.

** AWS services recommendation:**

There are no sustainability practices unique to SaaS applications.

| SaaS SUS 2: How do you maximize the value from the resources that the SaaS environment consumes? | | --- | |   |

SaaS, by its nature, tries to promote the sharing of infrastructure across tenants to maximize efficiency and economies of scale. SaaS providers should continually evaluate their opportunities to maximize infrastructure sharing to promote reduced energy consumption. SaaS providers should have an iterative improvement process that allows them to identify opportunities to limit excess resource consumption.

** AWS services recommendation:**

Development and deployment patterns

There are no sustainability practices unique to SaaS applications.

---

## Resources

**URL:** https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/sus-resources.md

Refer to the following resources to learn more about AWS best practices for sustainability.

**Documentation and blogs**

---
