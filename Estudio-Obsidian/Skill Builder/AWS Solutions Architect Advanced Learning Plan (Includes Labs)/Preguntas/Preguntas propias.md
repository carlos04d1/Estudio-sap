---
title: "Preguntas propias — AWS Certified Solutions Architect - Professional (SAP-C02 / SAP-C03)"
aliases:
  - "preguntas propias"
  - "Preguntas propias"
  - "Banco de preguntas propias"
tags:
  - certificacion/aws
  - sap-c02
  - sap-c03
  - skill-builder
  - preguntas
  - propias
status: activo
fuente: "Preguntas propias de práctica y simulación técnica redactadas a partir del temario oficial y casos reales de AWS Skill Builder"
---

# Preguntas propias — AWS Certified Solutions Architect - Professional (SAP-C02 / SAP-C03)

> [!abstract] Qué es este archivo
> Banco de **50 preguntas de práctica y simulación de alta fidelidad** organizadas en bloques de 10 por cada dominio oficial.
> Cada pregunta ha sido diseñada siguiendo el formato de examen real:
> - Opciones de respuesta homogéneas y limpias (sin decoradores, negritas ni pistas visuales que delaten la respuesta).
> - Respuestas y justificaciones técnicas protegidas dentro de bloques desplegables colapsados para permitir autoevaluación real.
> - Desglose exhaustivo de por qué la opción correcta es la mejor y por qué falla cada uno de los distractores.
> - Callout de trampa de examen con la regla de oro para retener.

---

## 📊 Registro de intentos

| # | Fecha | Bloque / Rango | Preguntas | Aciertos | % | Estado | Tareas / Temas a reforzar |
| - | ----- | -------------- | --------- | -------- | - | ------ | ------------------------- |
| — | *(pendiente)* | Todas las 50 preguntas | 50 | — | — | ⬜ por evaluar | Autoevaluación completa del banco |

---

## 📋 Distribución por Dominio (50 preguntas en 5 bloques de 10)

| Bloque | Dominio | Rango | Cantidad | Estado |
| ------ | ------- | ----- | -------- | ------ |
| **Bloque 1** | **Dominio 1: Organizational Complexity** | P01–P10 | 10 | 🟢 Completo |
| **Bloque 2** | **Dominio 2: Design for New Solutions** | P11–P20 | 10 | 🟢 Completo |
| **Bloque 3** | **Dominio 3: Continuous Improvement** | P21–P30 | 10 | 🟢 Completo |
| **Bloque 4** | **Dominio 4: Migration & Modernization** | P31–P40 | 10 | 🟢 Completo |
| **Bloque 5** | **Dominio 5: CI/CD, DevSecOps & Automation** | P41–P50 | 10 | 🟢 Completo |

---

# Bloque 1: Dominio 1

## Pregunta 1 de 50: Conectividad multi-cuenta inter-región con inspección centralizada

*Dominio 1 · Tarea: 1.1 — Diseñar estrategias de conectividad de redes*

### Enunciado

A multinational enterprise operates 60 AWS accounts within an organization in AWS Organizations across two AWS Regions: us-east-1 and eu-west-1. Each account contains a VPC hosting microservices that need to communicate with microservices in other accounts and Regions. Security policy mandates that all inter-VPC traffic must undergo deep packet inspection (DPI) with stateful rule filtering. The enterprise requires a centralized architecture that minimizes latency, avoids full-mesh VPC peering, and requires the LEAST operational overhead to scale as new accounts and VPCs are added. Which solution will meet these requirements?

### Opciones de respuesta

- A. Create VPC peering connections between all 60 VPCs in us-east-1 and all VPCs in eu-west-1. In each VPC, deploy high-availability clusters of third-party stateful firewall virtual appliances on Amazon EC2 across multiple Availability Zones behind Network Load Balancers. Update local VPC route tables in all 60 accounts to point inter-VPC traffic to the firewalls, and establish inter-region peering connections between every individual VPC pair.
- B. Deploy an AWS Transit Gateway in us-east-1 only. Share the Transit Gateway with all accounts across both Regions using AWS RAM. Deploy AWS Network Firewall in us-east-1 in a centralized inspection VPC. Configure an inter-region AWS Direct Connect gateway connection to route all European VPC traffic across trans-Atlantic private circuits into us-east-1 for deep packet inspection before sending to destination VPCs.
- C. In each Region, deploy an AWS Transit Gateway in a dedicated Network account. Share the Transit Gateways with the organization using AWS RAM. In each Region, deploy AWS Network Firewall into a dedicated Inspection VPC attached to the regional Transit Gateway with appliance mode enabled. Peer the two Transit Gateways across Regions. Route inter-VPC traffic through the Inspection VPC in each Region before traversing the Transit Gateway peering connection.
- D. In each Region, configure AWS PrivateLink endpoint services for each microservice in every account. Deploy interface VPC endpoints in all 60 VPCs across both Regions to establish private connectivity between services. Configure VPC Flow Logs to publish to central Amazon CloudWatch Logs log groups, and enable Amazon GuardDuty and Amazon Detective to fulfill the deep packet inspection requirement.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** C
>
> **Por qué es correcta:**
> Un Transit Gateway regional en una cuenta de red compartida mediante AWS RAM elimina la malla compleja de peering y escala a miles de VPCs. Desplegar AWS Network Firewall en una VPC de inspección dedicada con Appliance Mode activado en el attachment garantiza la simetría de flujo bidireccional requerida para firewalls con estado (stateful DPI). El peering nativo entre Transit Gateways conecta ambas regiones a través de la red privada de AWS con cifrado automático y mínimo overhead.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Una malla completa de VPC peering para 60 cuentas en 2 regiones genera cientos de conexiones individuales inmanejables, y clústeres de EC2 con firewalls de terceros añaden alta sobrecarga operativa de escalado y parches.
> - **Opción B:** Un Transit Gateway es regional y no puede conectarse directamente a VPCs de otra región sin un gateway local y peering. Enviar tráfico europeo a us-east-1 solo para inspección introduce latencia transatlántica inaceptable.
> - **Opción D:** GuardDuty y VPC Flow Logs analizan metadatos y eventos a posteriori; no realizan inspección profunda de paquetes (DPI) en línea ni filtrado con estado. Además, PrivateLink entre decenas de microservicios genera una complejidad y costo inasumibles.
>
> **Trampa de examen:**
> Para inspección centralizada con AWS Network Firewall o firewalls en Transit Gateway: siempre debe activarse Appliance Mode en el attachment de la VPC de inspección para garantizar la simetría de flujo (flow symmetry) y evitar caídas en conexiones con estado.

---

## Pregunta 2 de 50: Barrera de datos organizacional (Data Perimeter) en Amazon S3

*Dominio 1 · Tarea: 1.2 — Prescribir controles de seguridad y gobernanza*

### Enunciado

A financial institution is implementing a strict Data Perimeter strategy across 100 AWS accounts governed by AWS Organizations. The security team must ensure that sensitive data stored in Amazon S3 buckets can only be accessed by IAM principals belonging to the company's AWS Organization. Additionally, principals within the company's organization must be prevented from exfiltrating data to external S3 buckets owned by third parties from within the corporate network. Which combination of policies will satisfy these requirements with the LEAST operational overhead?

### Opciones de respuesta

- A. Configure a Service Control Policy (SCP) attached to the organization root that denies all s3 actions unless the request originates from specific corporate VPC endpoint IDs. In each member account, create IAM roles with permission boundaries that explicitly list every allowed corporate Amazon S3 bucket ARN, updating the policies as new buckets are created.
- B. In S3 bucket policies, add a condition requiring aws:PrincipalOrgID matching the company's Organization ID. Configure VPC endpoint policies on all S3 gateway endpoints with a condition requiring aws:ResourceOrgID matching the Organization ID, ensuring principals within the network cannot write to external buckets.
- C. Deploy an AWS Network Firewall rule group across all VPC egress points that performs TLS decryption and deep packet inspection on all outbound HTTPS calls to s3.amazonaws.com. Configure stateful inspection rules that evaluate HTTP request headers and drop any requests that do not present valid corporate identity session tokens.
- D. In all S3 bucket policies, add the aws:PrincipalArn condition explicitly listing all authorized IAM user and role ARNs across the 100 accounts. Configure an SCP on the organization root denying s3:PutObject and s3:GetObject to any S3 bucket that does not contain the mandatory resource tag Confidentiality:Corporate.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** B
>
> **Por qué es correcta:**
> La clave de condición aws:PrincipalOrgID en las políticas de bucket de S3 asegura que solo identidades de la organización corporativa accedan a los datos. La condición aws:ResourceOrgID en la política del VPC Gateway Endpoint de S3 impide que cualquier recurso o usuario dentro de la red corporativa envíe o lea datos de buckets de S3 que no pertenezcan a la organización corporativa, bloqueando la exfiltración a terceros sin requerir listar ARNs individuales.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Listar cientos de VPC IDs en SCPs excede rápidamente los límites de tamaño de las políticas SCP (5.120 bytes), y las permission boundaries con listas explícitas de buckets requieren mantenimiento constante.
> - **Opción C:** Inspeccionar TLS de endpoints de S3 con Network Firewall para evaluar cookies introduce latencia extrema, complejidad de certificados y sobrecarga operativa innecesaria.
> - **Opción D:** Listar ARNs de usuarios en bucket policies no escala en 100 cuentas, y condicionar por tags en SCP no bloquea la subida de datos a buckets de terceros donde el atacante no controla las etiquetas.
>
> **Trampa de examen:**
> Data Perimeter canónico de AWS: Identidades confiables en políticas de bucket con aws:PrincipalOrgID, y Recursos confiables en políticas de VPC Endpoint con aws:ResourceOrgID.

---

## Pregunta 3 de 50: Resolución híbrida y bidireccional de DNS a gran escala

*Dominio 1 · Tarea: 1.1 — Diseñar estrategias de conectividad de redes*

### Enunciado

A healthcare company has connected its on-premises data center to AWS through two AWS Direct Connect dedicated connections terminating at an AWS Transit Gateway. The company operates 80 VPCs across multiple accounts. The on-premises environment uses Active Directory DNS (corp.example.com). Workloads on AWS use Amazon Route 53 Private Hosted Zones (aws.example.com). On-premises clients must resolve domain names in the AWS Private Hosted Zones, and EC2 instances in all 80 VPCs must resolve on-premises domain names with high availability and minimal management as new VPCs are deployed. Which solution will meet these requirements?

### Opciones de respuesta

- A. In a central Shared Services VPC connected to the Transit Gateway, create Route 53 Resolver inbound endpoints and outbound endpoints across multiple Availability Zones. Configure on-premises DNS forwarders for aws.example.com pointing to the inbound endpoint IPs. Create a Route 53 Resolver forwarding rule for corp.example.com pointing to on-premises DNS servers, and share the rule across the organization using AWS RAM. Associate the shared rule and Private Hosted Zones with all 80 VPCs.
- B. Deploy custom BIND DNS servers on EC2 instances across multiple AZs in each of the 80 VPCs. Configure DHCP option sets in each VPC pointing to these local BIND servers. Configure zone transfers between BIND and on-premises Active Directory DNS servers over Direct Connect, and configure local conditional forwarding rules for both aws.example.com and corp.example.local to sync records continuously.
- C. Deploy Route 53 Resolver inbound and outbound endpoints independently inside all 80 VPCs. In each individual VPC, create conditional forwarding rules for corp.example.com pointing directly to the on-premises DNS server IP addresses over Direct Connect, and associate the Private Hosted Zone for aws.example.com with each VPC route table using separate VPC endpoint policies.
- D. Associate the Route 53 Private Hosted Zone for aws.example.com directly with the on-premises customer gateway router IP addresses using BGP community route advertisements over Direct Connect. Configure public Route 53 Hosted Zones with latency-based alias routing policies for corp.example.com to resolve corporate internal domain names across the AWS network.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** A
>
> **Por qué es correcta:**
> Los Inbound Endpoints en una VPC centralizada permiten a los servidores on-premises resolver dominios de Route 53 Private Hosted Zones. Los Outbound Endpoints permiten a las VPCs resolver dominios corporativos locales mediante una Forwarding Rule. Al compartir dicha regla con toda la organización mediante AWS RAM, cualquier VPC existente o futura la hereda automáticamente sin necesidad de desplegar endpoints adicionales en cada VPC.
>
> **Por qué fallan las demás opciones:**
> - **Opción B:** Desplegar servidores BIND en 80 VPCs (160+ instancias EC2) requiere gestión manual de parches, configuración de zonas y alta sobrecarga operativa.
> - **Opción C:** Crear endpoints de Resolver en las 80 VPCs genera costos masivos redundantes (se factura por ENI/hora de cada endpoint) cuando pueden centralizarse en una sola VPC compartida.
> - **Opción D:** Las zonas privadas de Route 53 solo se asocian a VPCs, no a routers mediante BGP. Además, las zonas públicas exponen los nombres internos a Internet.
>
> **Trampa de examen:**
> Arquitectura DNS Híbrida: Centraliza Inbound y Outbound Endpoints en una sola VPC de servicios compartidos y comparte las Forwarding Rules con toda la organización vía AWS RAM.

---

## Pregunta 4 de 50: Gobernanza estricta de regiones en AWS Organizations con servicios globales

*Dominio 1 · Tarea: 1.2 — Prescribir controles de seguridad y gobernanza*

### Enunciado

An enterprise manages 150 accounts under AWS Organizations. Corporate governance mandates that AWS resources may only be created in us-east-1 and us-west-2. The solutions architect must implement a Service Control Policy (SCP) attached to the organization root that blocks the creation of resources in any other Region. However, this policy must not break global AWS services, identity management, or CloudFront edge operations. Which configuration in the SCP will meet these requirements?

### Opciones de respuesta

- A. Create an SCP with an Allow effect specifying us-east-1 and us-west-2 under the aws:RequestedRegion condition key. Detach the default FullAWSAccess SCP from the organization root to restrict all member accounts to only the specified Regions, and attach local IAM boundary policies to permit administrators access to global management services.
- B. In AWS Control Tower, enable data residency guardrails exclusively on the Core OU. Disable AWS CloudTrail in all member accounts located outside us-east-1 and us-west-2, and configure an Amazon EventBridge rule in the management account to detect any API calls originating from unapproved regional endpoints.
- C. In AWS Config, create an organization-wide rule that detects resources provisioned in unapproved Regions. Link the non-compliant rule events to an AWS Systems Manager Automation document that runs ec2:TerminateInstances and s3:DeleteBucket, and configure SNS alerts to notify compliance administrators of the termination.
- D. Create an SCP with a Deny effect on all actions, with a condition using StringNotEquals on aws:RequestedRegion specifying us-east-1 and us-west-2, and add a condition using NotAction or StringNotLike for global services such as iam, organizations, route53, cloudfront, support, and wafv2. Attach the SCP to the organization root or work OUs.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** D
>
> **Por qué es correcta:**
> La condición global aws:RequestedRegion restringe las llamadas API a las regiones autorizadas. Sin embargo, los servicios globales (IAM, CloudFront, Route 53, Organizations, Support) envían llamadas a endpoints globales o no regionales. Si se aplica un Deny explícito sin excluirlos en NotAction o condiciones similares, se bloquea la autenticación, la gestión de roles y la consola de AWS.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Remover FullAWSAccess y usar solo un Allow por región rompe de inmediato todos los servicios globales, ya que sus llamadas no llevan la firma de las regiones especificadas.
> - **Opción B:** Aplicar guardrails solo en la Core OU deja desprotegidas las 150 cuentas de producción y desarrollo. Desactivar CloudTrail viola la seguridad básica.
> - **Opción C:** AWS Config es detectivo, no preventivo. Eliminar recursos después de creados causa disrupción y no evita que los datos se almacenen inicialmente en regiones prohibidas.
>
> **Trampa de examen:**
> En SCPs con Deny en aws:RequestedRegion, SIEMPRE deben excluirse los servicios globales (iam, route53, cloudfront, organizations, support) para no romper la operatividad básica de la cuenta.

---

## Pregunta 5 de 50: Ingress global multirregión con conmutación determinista en segundos

*Dominio 1 · Tarea: 1.3 — Diseñar arquitecturas fiables y resilientes a escala*

### Enunciado

An online payment gateway processes millions of financial transactions daily across us-east-1 and us-west-2 behind Application Load Balancers in both Regions. The architecture requires deterministic global traffic routing with client requests entering AWS at the closest Point of Presence, automated health checking with failover within 30 seconds between Regions without relying on client DNS caching behaviors, and static Anycast IP addresses that external partners can safelist in their corporate firewalls. Which solution will meet these requirements?

### Opciones de respuesta

- A. Configure Amazon Route 53 with an active-passive failover routing policy pointing to the two ALBs. Set the DNS record TTL to 10 seconds. Create Route 53 health checks associated with CloudWatch metric alarms in each Region to initiate regional traffic failover when the primary ALB reports sustained 5xx HTTP response codes.
- B. Deploy AWS Global Accelerator with two static Anycast IP addresses. Create an endpoint group for us-east-1 and an endpoint group for us-west-2, attaching the respective regional Application Load Balancers. Configure health checks in Global Accelerator with an interval of 10 seconds and a threshold of 3 consecutive checks to automate failover.
- C. Deploy an Amazon CloudFront distribution with Origin Shield enabled in us-east-1. Configure an origin group containing the primary ALB in us-east-1 and the secondary ALB in us-west-2 with 502/503/504 failover criteria, and configure CloudFront Functions to rewrite client request headers based on regional health.
- D. Establish an AWS Site-to-Site VPN with BGP route propagation between the VPCs in both Regions. Use Equal-Cost Multi-Path (ECMP) routing to steer traffic across the AWS backbone, and configure internal Network Load Balancers in each Region to handle payment transactions with mutual TLS encryption.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** B
>
> **Por qué es correcta:**
> AWS Global Accelerator proporciona 2 direcciones Anycast IPv4 estáticas globales ideales para listas blancas de firewalls de socios. El tráfico entra por el PoP de AWS más cercano y viaja por la red troncal privada de AWS. Además, el failover ocurre a nivel de capa de red en menos de 30 segundos (3 intervalos de 10 seg) sin verse afectado por DNS caching o resolvers de clientes que ignoran el TTL.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Route 53 depende del DNS; muchos resolvers de clientes almacenan en caché las respuestas durante decenas de minutos ignorando el TTL (DNS pinning), retrasando el failover. Además, los ALBs no tienen IPs estáticas fijas.
> - **Opción C:** CloudFront utiliza dominios dinámicos y un pool masivo de IPs variables; no proporciona dos IPs estáticas fijas dedicadas para safelisting en firewalls de terceros.
> - **Opción D:** Site-to-Site VPN es para conectar redes privadas corporativas on-premises, no para el ingreso de clientes y socios comerciales públicos en Internet.
>
> **Trampa de examen:**
> Si el escenario exige IPs estáticas para safelisting y conmutación por error en menos de un minuto sin depender de la caché DNS de los clientes, la respuesta siempre es AWS Global Accelerator.

---

## Pregunta 6 de 50: Auditoría inmutable de CloudTrail hacia una cuenta central de Log Archive

*Dominio 1 · Tarea: 1.2 — Prescribir controles de seguridad y gobernanza*

### Enunciado

A regulated enterprise with 80 AWS accounts in AWS Organizations must centralize all API activity logs. The compliance framework mandates that all management and data events across all accounts and Regions must be logged and stored in a dedicated Log Archive AWS account in a central S3 bucket. Neither account administrators in member accounts nor the AWS Organizations management account root user may be able to modify, delete, or shorten the retention period of the stored logs for 10 years. CloudTrail log files must be encrypted with a Customer Managed Key (CMK) in AWS KMS. Which solution satisfies these requirements?

### Opciones de respuesta

- A. In the Log Archive account, create an S3 bucket with S3 Object Lock enabled in compliance mode with a 10-year default retention period. Create a KMS CMK with a key policy allowing cloudtrail.amazonaws.com to generate data keys. In the management account, create an organization trail with the IncludeGlobalServiceEvents and IsMultiRegionTrail flags enabled, pointing to the central S3 bucket in the Log Archive account and configured with the KMS CMK.
- B. In the management account, create a central S3 bucket with S3 Versioning and S3 Lifecycle rules configured to transition objects to S3 Glacier Flexible Retrieval after 30 days and delete after 10 years. Encrypt the bucket with the default AWS managed key aws/s3, and create an organization trail with multi-Region logging enabled delivering to this central bucket.
- C. In the Log Archive account, create an S3 bucket with S3 Object Lock configured in governance mode for a 10-year retention duration. Attach an SCP to the organization root that denies s3:Delete actions on the log bucket ARN, and configure individual CloudTrail trails in all 80 member accounts using AWS CloudFormation StackSets delivering logs to this central bucket.
- D. Configure Amazon CloudWatch Logs log groups in each of the 80 member accounts with a 10-year retention policy. Use CloudWatch metric filters to send all log events to Amazon Kinesis Data Firehose in the Log Archive account, and configure Firehose to stream the records into an Amazon OpenSearch Service cluster with SSE-KMS encryption.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** A
>
> **Por qué es correcta:**
> S3 Object Lock en Compliance Mode garantiza que absolutamente nadie, incluido el usuario root de la cuenta de gestión o de la cuenta de archivo, pueda borrar objetos ni reducir el período de retención durante los 10 años. Un Organization Trail multi-región captura todos los eventos automáticamente, y una clave KMS CMK con la política adecuada permite a CloudTrail cifrar los registros entre cuentas.
>
> **Por qué fallan las demás opciones:**
> - **Opción B:** S3 Versioning y Lifecycle sin Object Lock Compliance Mode no impiden que un administrador o usuario root borre permanentemente versiones de objetos. Además, la clave administrada aws/s3 no admite políticas de clave personalizadas para cruce de cuentas.
> - **Opción C:** Governance Mode permite que usuarios con permisos de bypass eliminen objetos. Además, los SCPs no aplican al usuario root de la cuenta de gestión.
> - **Opción D:** Mantener 10 años de retención en CloudWatch Logs para 80 cuentas genera un costo astronómico de almacenamiento comparado con S3 y no provee el estándar legal de inmutabilidad de Object Lock Compliance Mode.
>
> **Trampa de examen:**
> S3 Object Lock en Governance Mode admite bypass; solo Compliance Mode garantiza inmutabilidad absoluta donde ni el usuario root puede eliminar o alterar los archivos de auditoría.

---

## Pregunta 7 de 50: Inspección centralizada de salida a Internet con AWS Network Firewall

*Dominio 1 · Tarea: 1.1 — Diseñar estrategias de conectividad de redes*

### Enunciado

A retail company hosts microservices across 50 production VPCs. All microservices require outbound Internet access to communicate with third-party payment gateways and external APIs. Direct outbound access from production VPCs via local Internet Gateways is strictly prohibited. All outbound Internet traffic must be filtered using stateful domain name (FQDN) allowlists and deep packet inspection. The solution must minimize NAT Gateway hourly charges and scale seamlessly without deploying individual NAT Gateways in every VPC. Which network architecture should the solutions architect implement?

### Opciones de respuesta

- A. In each of the 50 production VPCs, deploy an AWS Network Firewall and an AWS NAT Gateway in a dedicated public subnet. Configure local VPC route tables with a default route (0.0.0.0/0) pointing to the NAT Gateway, and manage independent domain list rule groups inside each member account using customized CloudFormation templates.
- B. In each production VPC, create a VPC peering connection to a centralized Proxy VPC in a Shared Services account. Deploy a fleet of Squid proxy servers on Amazon EC2 instances behind an internal Application Load Balancer in the Proxy VPC, and configure proxy client environment variables in all production instances to route HTTP and HTTPS traffic.
- C. In a dedicated Network Egress account, deploy a centralized Egress VPC connected to the regional Transit Gateway. In the Egress VPC, launch AWS Network Firewall and NAT Gateways across multiple AZs. Configure Transit Gateway route tables to direct outbound 0.0.0.0/0 traffic to the Egress VPC. In AWS Network Firewall, configure stateful SNORT rule groups for domain filtering.
- D. Attach an Internet Gateway directly to each production VPC across all 50 accounts. Configure egress-only Internet Gateways in the private subnets, apply strict Network ACLs blocking outbound traffic to all destinations except corporate IP ranges, and configure Amazon Route 53 Resolver DNS Firewall rules in each account to block unauthorized domains.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** C
>
> **Por qué es correcta:**
> Centralizar la salida a Internet en una Egress VPC conectada a Transit Gateway evita desplegar NAT Gateways redundantes en cada una de las 50 VPCs, reduciendo drásticamente los costos fijos por hora. AWS Network Firewall en la Egress VPC inspecciona los flujos salientes aplicando reglas con estado para permitir solo los nombres de dominio autorizados (FQDN allowlists) antes de pasar por los NAT Gateways hacia el Internet Gateway.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Desplegar Network Firewall y NAT Gateways en cada una de las 50 VPCs (150+ dispositivos en total) multiplica enormemente los costos operativos y de licenciamiento.
> - **Opción B:** VPC peering no soporta enrutamiento transitivo a través de proxies sin complejidad extrema, y administrar clústeres Squid en EC2 genera gran sobrecarga de mantenimiento.
> - **Opción D:** Los Egress-only Internet Gateways son exclusivamente para tráfico IPv6; no funcionan con IPv4. Además, las IPs de APIs externas son dinámicas y no pueden filtrarse por Security Groups estáticos.
>
> **Trampa de examen:**
> Para reducir costos de NAT Gateway y centralizar el filtrado de dominios: centraliza el tráfico saliente en una Egress VPC con AWS Network Firewall y NAT Gateways compartidos mediante Transit Gateway.

---

## Pregunta 8 de 50: ABAC dinámico a escala con IAM Identity Center y proveedor de identidad

*Dominio 1 · Tarea: 1.2 — Prescribir controles de seguridad y gobernanza*

### Enunciado

An enterprise has 200 AWS accounts organized by project teams in AWS Organizations. The enterprise has 3,000 developers who authenticate using an external corporate identity provider integrated with AWS IAM Identity Center via SAML 2.0. The security team currently manages over 400 static permission sets, which has become unmaintainable. The security team wants to transition to an Attribute-Based Access Control (ABAC) model so that developers can only manage AWS resources that belong to their assigned CostCenter and Project tags, and developers must not be able to modify or delete the tags on resources they create. Which combination of steps will achieve this requirement with the LEAST operational overhead?

### Opciones de respuesta

- A. In each of the 200 accounts, create custom IAM policies for each developer explicitly listing their allowed EC2 and S3 resource ARNs. Automate daily policy updates across all member accounts using an AWS Lambda function reading user-to-project mappings from an Amazon S3 CSV manifest.
- B. In IAM Identity Center, create a dedicated permission set for every unique CostCenter and Project combination across the enterprise. Assign developers to their corresponding permission sets using automated synchronization with Active Directory security groups.
- C. In AWS Organizations, attach a Service Control Policy (SCP) to the organization root that denies all EC2 and S3 API actions unless the IAM role session name exactly matches the CostCenter and Project resource tags attached to the target AWS resource.
- D. In IAM Identity Center, configure Attributes for access control to map CostCenter and Project from the IdP SAML assertion. Create one consolidated permission set conditioned on aws:PrincipalTag matching aws:ResourceTag, deny untagging where tags match, and enforce aws:RequestTag on creation.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** D
>
> **Por qué es correcta:**
> El modelo ABAC en IAM Identity Center permite reemplazar cientos de permission sets estáticos por uno solo. Mapea los atributos del IdP a tags de principal (aws:PrincipalTag) y los compara en tiempo de ejecución con las etiquetas del recurso (aws:ResourceTag). Denegar tag:UntagResources y exigir aws:RequestTag en la creación evita que los usuarios eludan el control de acceso eliminando o alterando las etiquetas.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Gestionar políticas basadas en roles con ARNs fijos en 200 cuentas genera miles de políticas estáticas imposibles de mantener y satura los límites de IAM.
> - **Opción B:** Crear un permission set para cada combinación de CostCenter y Project es RBAC tradicional y multiplicaría los conjuntos de permisos a cientos, aumentando la carga operativa.
> - **Opción C:** Los SCPs no evalúan de forma dinámica las comparaciones entre tags de principal SAML y tags de recursos con la granularidad necesaria para controlar accesos internos a nivel de API.
>
> **Trampa de examen:**
> ABAC canónico en AWS: Mapea atributos en Attributes for access control de IAM Identity Center y usa una sola política comparando aws:PrincipalTag con aws:ResourceTag, colapsando cientos de permission sets.

---

## Pregunta 9 de 50: Gobernanza de compromisos de ahorro (Savings Plans / RIs) entre cuentas

*Dominio 1 · Tarea: 1.5 — Determinar estrategias de visibilidad y optimización de costos*

### Enunciado

A digital media enterprise operates 40 AWS accounts under a single consolidated billing organization in AWS Organizations. The accounts are divided into two Organizational Units (OUs): Production and Development. The enterprise purchases Compute Savings Plans and EC2 Instance Savings Plans in a designated FinOps billing account. Recently, the FinOps team discovered that idle or low-priority EC2 instances in the Development OU are automatically absorbing the Savings Plans discounts, leaving mission-critical production workloads in the Production OU paying on-demand rates. The enterprise needs to ensure that Production workloads receive first priority for discounts, Development accounts do not consume discounts intended for Production, and the solution requires the LEAST administrative effort. Which solution will achieve this goal?

### Opciones de respuesta

- A. In the AWS Billing and Cost Management console of the management account, navigate to Preferences and turn off discount sharing for all accounts in the Development OU. Keep discount sharing enabled between the FinOps account and accounts in the Production OU.
- B. Create a Service Control Policy (SCP) attached to the Development OU that denies the ec2:RunInstances action for any EC2 instance type or family covered by a corporate Savings Plan or Reserved Instance purchased by the central FinOps account.
- C. Move all member accounts in the Development OU out of the current AWS Organization into a completely separate standalone billing organization, establishing independent consolidated billing and payment methods outside the corporate FinOps structure.
- D. In AWS Budgets, configure an automated budget action in each Development account that triggers an AWS Systems Manager Automation runbook to stop running EC2 instances whenever monthly compute usage exceeds 500 dollars per account.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** A
>
> **Por qué es correcta:**
> En AWS Organizations con Consolidated Billing, la funcionalidad nativa de Discount Sharing (Uso compartido de descuentos de RI y Savings Plans) permite desactivar el beneficio para cuentas específicas (en este caso, la OU Development). Esto garantiza que las instancias de desarrollo nunca absorban los descuentos comprados por FinOps, canalizando el 100% del beneficio hacia las cuentas de Production con solo un clic en la consola de facturación.
>
> **Por qué fallan las demás opciones:**
> - **Opción B:** Un SCP que prohíba tipos de instancias impide a los desarrolladores usar las instancias necesarias para sus pruebas y no resuelve la lógica de distribución financiera de descuentos.
> - **Opción C:** Mover las cuentas fuera de la organización destruye la gobernanza centralizada, los guardrails de SCP, la visibilidad común y los descuentos por volumen de la factura unificada.
> - **Opción D:** Detener instancias no evita que, mientras estén encendidas, consuman las horas de descuento de Savings Plans en tiempo real antes que las de producción.
>
> **Trampa de examen:**
> Para evitar que cuentas secundarias (Dev/Test) consuman Savings Plans o RIs corporativos: desactiva el Discount Sharing en las preferencias de facturación de la cuenta de gestión.

---

## Pregunta 10 de 50: Replicación transaccional activa-activa con Amazon DynamoDB Global Tables

*Dominio 1 · Tarea: 1.3 — Diseñar arquitecturas fiables y resilientes a escala*

### Enunciado

A global retail platform requires a multi-region active-active database layer across us-east-1 and eu-west-1 to support local low-latency read and write operations. The business requirements mandate an RPO of less than 1 second and an RTO of less than 5 seconds in the event of a regional outage, automatic conflict resolution without custom application reconciliation code, encryption at rest using Customer Managed Keys (CMKs) in each Region, and minimal operational overhead to manage database replication and failover. Which solution meets these requirements?

### Opciones de respuesta

- A. Deploy Amazon Aurora PostgreSQL in us-east-1 as the primary cluster. Create an Aurora cross-Region read replica in eu-west-1, and enable write-forwarding in the application configuration to send all write requests from Europe to the US primary endpoint.
- B. Deploy an Amazon DynamoDB Global Table with replica tables in us-east-1 and eu-west-1. Configure each regional replica table to use a customer managed key (CMK) in its respective Region, and configure applications in each Region to write locally.
- C. Deploy standalone Amazon DynamoDB tables in each Region. Deploy AWS Lambda functions triggered by DynamoDB Streams in both Regions to replicate item changes bidirectionally across Regions using asynchronous cross-region API calls.
- D. Deploy Amazon DocumentDB Multi-Region clusters across us-east-1 and eu-west-1 with bidirectional Apache Kafka replication deployed on Amazon EC2 instances in both Regions to synchronize document updates across the AWS backbone.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** B
>
> **Por qué es correcta:**
> Amazon DynamoDB Global Tables proporciona replicación multimaestro bidireccional completamente gestionada con latencias de propagación sub-segundo (RPO < 1s). Cuenta con resolución nativa de conflictos (Last-Writer-Wins) sin código custom. Admite cifrado CMK regional en cada réplica y al ser activo-activo simétrico, el failover ante caída regional es casi instantáneo (RTO ~0).
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Aurora con write-forwarding es activo-pasivo; las escrituras desde Europa sufren alta latencia de ida y vuelta transatlántica y el failover requiere promover la réplica (tardando minutos, violando el RTO de 5 seg).
> - **Opción C:** Replicar bidireccionalmente con Lambda y DynamoDB Streams añade gran complejidad operativa, latencia y riesgo de bucles infinitos de replicación que Global Tables ya resuelve de forma nativa.
> - **Opción D:** Administrar un clúster Kafka en EC2 para replicación de bases de datos genera una altísima carga de mantenimiento y no ofrece la disponibilidad gestionada de DynamoDB Global Tables.
>
> **Trampa de examen:**
> DynamoDB Global Tables es la solución nativa para bases de datos Active-Active Multi-Region con RPO < 1s y RTO ~0, resolución Last-Writer-Wins automática y soporte de CMKs independientes por región.

---


# Bloque 2: Dominio 2

## Pregunta 11 de 50: Actualización mayor de motor de base de datos sin tiempo de inactividad

*Dominio 2 · Tarea: 2.1 — Diseñar estrategias de despliegue*

### Enunciado

A critical financial application uses an Amazon Aurora PostgreSQL cluster. The company must perform a major engine version upgrade to access new compliance features. The application cannot tolerate more than 1 minute of downtime during the cutover window. Furthermore, the company requires a rollback strategy that preserves zero data loss in case unexpected application incompatibilities arise after the cutover. Which deployment strategy meets these requirements with the LEAST operational effort?

### Opciones de respuesta

- A. Create a manual snapshot of the existing Aurora PostgreSQL cluster. Restore the snapshot into a brand new cluster running the upgraded major version, perform application validation tests, and manually update the application connection strings.
- B. Use AWS Database Migration Service (AWS DMS) to perform a full load and continuous replication to a newly provisioned Aurora cluster running the upgraded version. Stop the DMS task during the maintenance window and switch application endpoints.
- C. Use Amazon Aurora Blue/Green Deployments to create a green environment with the target major engine version. Perform validation on the green environment, and initiate switchover while keeping the blue environment intact for instant rollback.
- D. Modify the existing Aurora PostgreSQL cluster in-place using the AWS CLI modify-db-cluster command with the apply-immediately flag enabled, and monitor the upgrade progress and error logs through Amazon CloudWatch metrics.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** C
>
> **Por qué es correcta:**
> Amazon Aurora Blue/Green Deployments crea un entorno de prueba duplicado y mantiene la replicación lógica sincronizada sin pérdida de datos. La conmutación (switchover) toma típicamente menos de 1 minuto (a menudo bajo 30 segundos) mediante guardrails de tiempo y conmutación de nombres DNS integrados. Si surge un problema, el entorno Blue original se mantiene disponible para un rollback seguro.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Restaurar un snapshot para un volumen grande toma horas y no replica los datos que sigan escribiéndose durante el proceso, generando pérdida de datos o tiempos de corte extensos.
> - **Opción B:** Configurar DMS manualmente con esquemas y tablas LOB complejas requiere alta sobrecarga de configuración y validación en comparación con la función nativa de Blue/Green Deployments de Aurora.
> - **Opción D:** Una actualización in-place con apply-immediately de una versión mayor bloquea la base de datos durante varios minutos o decenas de minutos, violando el límite de 1 minuto de inactividad, y no ofrece marcha atrás directa sin restaurar un snapshot.
>
> **Trampa de examen:**
> Para actualizaciones mayores de versión en Aurora o RDS con tiempo de inactividad mínimo (< 1 minuto) y rollback seguro: la solución nativa recomendada es Amazon RDS/Aurora Blue/Green Deployments.

---

## Pregunta 12 de 50: Disaster Recovery multirregión para clústeres de contenedores con GitOps

*Dominio 2 · Tarea: 2.2 — Diseñar soluciones de continuidad de negocio*

### Enunciado

A travel booking portal operates on an Amazon EKS cluster in us-east-1. The portal requires a cross-region Disaster Recovery strategy to eu-central-1 with an RTO of less than 5 minutes and an RPO of less than 1 minute. The application manifests and configurations are managed in Git repositories. The database is already using Amazon DynamoDB Global Tables. Which architecture provides the required failover capability with the LEAST operational overhead?

### Opciones de respuesta

- A. Provision a standby Amazon EKS cluster in eu-central-1. Deploy a GitOps operator in both clusters synchronizing deployments from the Git repository, and use Amazon Route 53 Application Recovery Controller (ARC) routing controls for automated failover.
- B. Create an AWS Lambda function triggered by Amazon CloudWatch alarms during a regional failure to execute aws eks create-cluster via the AWS CLI in eu-central-1 and deploy all Kubernetes application manifests using automated kubectl scripts.
- C. Use AWS Backup to take hourly snapshots of the Amazon EKS cluster worker node EBS volumes in us-east-1. In the event of a regional disaster, copy and restore the EBS volumes in eu-central-1 and launch new EC2 worker nodes.
- D. Deploy a single Amazon EKS control plane in us-east-1 spanning worker nodes across both us-east-1 and eu-central-1 over an inter-region VPC peering connection, configuring pod topology spread constraints to balance replicas across Regions.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** A
>
> **Por qué es correcta:**
> Tener un clúster standby activo gobernado por GitOps (como ArgoCD o Flux) asegura que la infraestructura de contenedores esté idéntica y lista en todo momento sin retrasos de aprovisionamiento. Route 53 Application Recovery Controller (ARC) provee conmutadores de enrutamiento altamente confiables en plano de datos que ejecutan el desvío de tráfico en segundos sin depender del plano de control de Route 53, cumpliendo sobradamente el RTO < 5 min.
>
> **Por qué fallan las demás opciones:**
> - **Opción B:** Crear un clúster EKS desde cero toma entre 10 y 15 minutos solo para el plano de control, lo que viola directamente el RTO de 5 minutos.
> - **Opción C:** Restaurar volúmenes EBS de nodos EKS entre regiones no recupera el plano de control gestionado de Kubernetes ni recrea las definiciones de pods y servicios de forma confiable.
> - **Opción D:** Los clústeres de Amazon EKS son regionales y no pueden extender nodos de trabajo hacia otra región de AWS; los planos de control de EKS no operan en modo multi-región stretch.
>
> **Trampa de examen:**
> Amazon EKS es un servicio regional y no puede extenderse entre regiones. Para RTO < 5 min, usa un clúster standby pre-aprovisionado sincronizado mediante GitOps y gestionado por Route 53 ARC.

---

## Pregunta 13 de 50: Diseño de API segura con autenticación mTLS y rotación de credenciales

*Dominio 2 · Tarea: 2.3 — Determinar controles de seguridad según requerimientos*

### Enunciado

An enterprise B2B service exposes a REST API to external corporate partners. To meet strict regulatory banking requirements, the architecture must enforce mutual TLS (mTLS) authentication with custom client certificates, inspect requests for OWASP Top 10 web vulnerabilities, prevent public exposure of the backend microservices hosted on EC2 instances in private subnets, and automatically rotate backend database credentials every 30 days without downtime. Which solution will meet these requirements?

### Opciones de respuesta

- A. Deploy an Application Load Balancer in public subnets configured with a mutual TLS (mTLS) listener. Route partner traffic directly to private EC2 instances, and use AWS Systems Manager Parameter Store with an EC2 cron job to rotate database passwords monthly.
- B. Deploy an Amazon CloudFront distribution with AWS WAF attached. Configure CloudFront origin request policies to forward and validate partner client certificates at the edge, and store database credentials in an Amazon S3 bucket encrypted with SSE-S3.
- C. Configure a Network Load Balancer with TLS termination and forward client certificates to backend EC2 instances via custom HTTP headers. Store database credentials in AWS Secrets Manager and trigger periodic EC2 reboots via EventBridge to reload them.
- D. Deploy an Amazon API Gateway regional REST API with a custom domain configured for mTLS using an S3 truststore and AWS WAF attached. Route traffic via a VPC Link to an internal NLB, and store credentials in Secrets Manager with automatic Lambda rotation.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** D
>
> **Por qué es correcta:**
> Amazon API Gateway soporta mTLS de forma nativa en nombres de dominio personalizados validando certificados contra un truststore en S3. La integración con AWS WAF bloquea ataques OWASP Top 10. El uso de VPC Link permite comunicarse con servicios internos en subredes privadas sin exponerlos a Internet. AWS Secrets Manager con una función Lambda de rotación nativa rota credenciales de base de datos de manera transparente y sin tiempo de inactividad.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Parameter Store no tiene rotación automática administrada de base de datos nativa con doble secret (como Secrets Manager) y los cron jobs en EC2 causan inconsistencias y tiempos de caída.
> - **Opción B:** CloudFront por sí solo no termina mTLS validando un truststore de clientes corporativos de la misma manera que API Gateway mTLS nativo. Guardar credenciales en texto plano en S3 es una violación grave de seguridad.
> - **Opción C:** Pasar certificados en headers HTTP tras terminación en NLB es propenso a suplantación si no se firma criptográficamente, y reiniciar instancias EC2 para rotar credenciales provoca disrupción del servicio.
>
> **Trampa de examen:**
> Para APIs con requerimiento de mutual TLS (mTLS) e integración con microservicios privados: usa Amazon API Gateway con dominio mTLS (S3 truststore) + VPC Link hacia un NLB interno + AWS Secrets Manager para rotación sin downtime.

---

## Pregunta 14 de 50: Arquitectura desacoplada de alta resiliencia con procesamiento por lotes parcial

*Dominio 2 · Tarea: 2.4 — Diseñar estrategias para cumplir requerimientos de fiabilidad*

### Enunciado

An e-commerce platform processes high-priority order requests that must be processed strictly in the order they are received, without duplicates. The orders are processed in batches of 10 by an AWS Lambda function. If a single order within a batch fails due to an unexpected transient error, only the failing order should be retried, while successfully processed orders in the same batch must not be reprocessed. Unprocessable orders after 5 retries must be moved to secondary storage for forensic analysis without blocking the main processing stream. Which solution meets these requirements with the LEAST operational overhead?

### Opciones de respuesta

- A. Publish orders to an Amazon Kinesis Data Stream. Configure a Lambda event source mapping with a batch size of 10, and implement custom application logic to verify idempotency keys in Amazon DynamoDB before processing each order record.
- B. Send orders to an Amazon SQS FIFO queue with a Dead Letter Queue (DLQ) configured with maxReceiveCount set to 5. Enable ReportBatchItemFailures on the Lambda event source mapping and return only the failed message IDs in batchItemFailures.
- C. Send orders to an Amazon SQS Standard queue. Configure a Lambda trigger with a batch size of 10, and inside the function catch block programmatically delete all successfully processed messages from the queue except the failed message ID.
- D. Send orders to an Amazon SNS FIFO topic that fans out to 10 standard Amazon SQS queues. Configure separate AWS Lambda consumer functions to process one queue per worker with exponential backoff retry policies.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** B
>
> **Por qué es correcta:**
> SQS FIFO garantiza orden estricto (First-In, First-Out) y procesamiento exactamente una vez (de-duplicación). La funcionalidad ReportBatchItemFailures en el event source mapping de Lambda permite devolver solo los IDs de los mensajes que fallaron, de modo que SQS reintente exclusivamente esos mensajes individuales sin volver a ejecutar los 9 mensajes exitosos del lote. El DLQ con maxReceiveCount=5 aísla los mensajes venenosos sin bloquear la cola FIFO.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Kinesis procesa particiones completas; si un registro falla en una partición Kinesis, todo el shard se bloquea hasta que el registro pase o expire (a menos que se divida el lote), requiriendo lógica de idempotencia custom compleja.
> - **Opción C:** SQS Standard no garantiza orden estricto (puede entregar mensajes desordenados y duplicados). Además, borrar mensajes manualmente en el código en lugar de usar ReportBatchItemFailures es ineficiente y propenso a errores.
> - **Opción D:** Fan-out a 10 colas estándar rompe el orden de los mensajes en el procesamiento y añade una sobrecarga innecesaria de recursos.
>
> **Trampa de examen:**
> Para lotes de Lambda con SQS (especialmente FIFO): siempre usa ReportBatchItemFailures para devolver los messageId fallidos y evitar que los mensajes exitosos se reprocesen innecesariamente.

---

## Pregunta 15 de 50: Almacenamiento de ultra-alto rendimiento para cómputo genómico intensivo

*Dominio 2 · Tarea: 2.5 — Diseñar soluciones para cumplir objetivos de rendimiento*

### Enunciado

A biotechnology research institute runs genomic sequencing workloads on a cluster of Amazon EC2 instances in an Auto Scaling group. The workload requires sub-millisecond file system latency, hundreds of thousands of IOPS, and several gigabytes per second of throughput against shared data sets that are currently stored in an Amazon S3 bucket. The analysis runs periodically for 48-hour bursts. The solution must provide high-performance POSIX file access and synchronize data back to Amazon S3 automatically with minimal management. Which storage architecture should be deployed?

### Opciones de respuesta

- A. Deploy an Amazon FSx for Lustre persistent file system linked to the Amazon S3 bucket with an automated data repository association (DRA) to import and export changes. Mount the FSx for Lustre file system across all EC2 worker instances.
- B. Deploy an Amazon Elastic File System (EFS) file system with General Purpose performance mode and provisioned throughput. Mount the EFS file system via NFS on all EC2 instances and run a scheduled rsync script to transfer files to Amazon S3.
- C. Create an Amazon EBS Provisioned IOPS SSD (io2 Block Express) volume of 64 TB. Attach the EBS volume to a primary EC2 instance and share the storage volume across the compute cluster using a Samba Windows network file share.
- D. Configure EC2 instances with local NVMe Instance Store SSDs. Develop a custom daemon that continuously downloads input objects from Amazon S3 using the AWS CLI and uploads genomic analysis results using multipart uploads.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** A
>
> **Por qué es correcta:**
> Amazon FSx for Lustre está diseñado específicamente para cargas de trabajo HPC, aprendizaje automático y procesamiento genómico, ofreciendo latencias de sub-milisegundo, millones de IOPS y cientos de GB/s de rendimiento. Su integración nativa con Amazon S3 mediante Data Repository Association (DRA) sincroniza archivos bidireccionalmente de forma automática y transparente sin scripts externos.
>
> **Por qué fallan las demás opciones:**
> - **Opción B:** Amazon EFS tiene latencias de varios milisegundos y un modelo de throughput más costoso para cargas HPC que demandan gigabytes por segundo continuos. Además, usar rsync para sincronizar con S3 es ineficiente y propenso a fallas.
> - **Opción C:** EBS io2 Block Express es un almacenamiento en bloque que solo puede montarse como Multi-Attach en modo compartido por un número muy limitado de instancias (máximo 16) y requiere un cluster file system no nativo como GFS2. Samba añade un cuello de botella severo.
> - **Opción D:** Usar daemons personalizados para transferir archivos entre Instance Store y S3 reinventa la rueda, carece de la interfaz POSIX compartida entre instancias y añade una sobrecarga operativa extrema.
>
> **Trampa de examen:**
> Cargas de trabajo HPC, ML o genómica que requieren acceso POSIX compartido, millones de IOPS, GB/s de throughput y sincronización nativa con S3: la respuesta es siempre Amazon FSx for Lustre.

---

## Pregunta 16 de 50: Procesamiento de imágenes costo-eficiente con escalado elástico y Spot

*Dominio 2 · Tarea: 2.6 — Determinar estrategias de optimización de costos*

### Enunciado

A digital photography company processes over 500,000 raw image uploads daily. The processing pipeline is asynchronous: users upload images to an Amazon S3 bucket, and processed thumbnails and metadata must be generated within 4 hours. The volume of uploads fluctuates wildly throughout the day, with major peaks during evening hours. The company runs containerized image processing workers on Amazon EKS. Which combination of architectural choices will minimize compute and storage costs while maintaining the 4-hour SLA?

### Opciones de respuesta

- A. Configure an Amazon S3 event notification to invoke AWS Lambda functions for all uploaded images. Run the Lambda functions with maximum memory allocation (10,240 MB) and configure Provisioned Concurrency to absorb evening peak traffic.
- B. Deploy Amazon EKS worker nodes on EC2 On-Demand instances using an Auto Scaling group managed by the Kubernetes Cluster Autoscaler with a fixed minimum size of 20 instances. Store all raw and processed images in S3 Standard.
- C. Send S3 upload events to an Amazon SQS queue. In the EKS cluster, deploy Karpenter to provision diverse EC2 Spot instances based on queue depth, and configure an S3 Lifecycle rule to transition raw images to S3 Intelligent-Tiering immediately.
- D. Purchase 3-year EC2 Reserved Instances sized for the evening peak processing capacity. Configure the Kubernetes worker pods with static CPU and memory requests and deploy them onto dedicated EC2 hosts with S3 Standard storage.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** C
>
> **Por qué es correcta:**
> El uso de una cola SQS desacopla la ingesta de las subidas y actúa como búfer natural para el SLA holgado de 4 horas. Karpenter escala rápidamente nodos EC2 Spot diversificados según la profundidad de la cola, ahorrando hasta un 90% en costos de cómputo frente a On-Demand. S3 Intelligent-Tiering optimiza el costo del almacenamiento automáticamente sin penalizaciones de recuperación.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Provisioned Concurrency en Lambda cobra por capacidad ociosa las 24 horas del día, lo que resulta sumamente costoso para cargas que fluctúan y no requieren procesamiento en tiempo real.
> - **Opción B:** Mantener 20 instancias On-Demand como mínimo fijo genera un gasto inútil en horas valle cuando no hay procesamiento activo.
> - **Opción D:** Comprar Reserved Instances a 3 años basadas en la capacidad del pico nocturno obliga a pagar por capacidad ociosa durante la mayor parte del día, lo que es la antítesis de la optimización de costos.
>
> **Trampa de examen:**
> Cargas por lotes desacopladas con ventanas de tiempo holgadas (horas) y picos variables: la combinación más costo-eficiente es SQS + EC2 Spot (con Karpenter o Auto Scaling mixto) + S3 Intelligent-Tiering.

---

## Pregunta 17 de 50: Segmentación de red corporativa a escala global con AWS Cloud WAN

*Dominio 2 · Tarea: 2.3 — Determinar controles de seguridad según requerimientos*

### Enunciado

An enterprise has a global cloud footprint across 4 AWS Regions and 6 on-premises corporate offices connected via AWS Direct Connect. The enterprise needs to establish isolated network segments for Production, Development, and Corporate Shared Services across all Regions and on-premises environments. Security mandates that Development workloads must never be able to reach Production workloads, but both must reach Shared Services. The enterprise wants to manage global network routing and segmentation policies centrally through declarative policy documents rather than managing regional Transit Gateway route tables individually. Which solution should be implemented?

### Opciones de respuesta

- A. Deploy a full mesh of inter-region VPC peering connections across all 4 Regions and member accounts. Configure Security Groups in every VPC using managed IP prefix lists to restrict network traffic between Development and Production CIDR blocks.
- B. Deploy AWS Cloud WAN with a global core network policy defining segments for Production, Development, and SharedServices. Configure policy routing to isolate Production and Development while allowing both to reach SharedServices, attaching VPCs and Direct Connect gateways.
- C. Deploy an AWS Transit Gateway in each Region and peer all Transit Gateways in a full mesh. Create separate route tables for Production and Development in each gateway, and use AWS Systems Manager scripts to synchronize route entries between Regions.
- D. Deploy an AWS Network Firewall endpoint inside every production and development VPC across all accounts. Configure stateful firewall rule groups locally in each account to inspect and drop any packets originating from unapproved environment CIDRs.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** B
>
> **Por qué es correcta:**
> AWS Cloud WAN proporciona un modelo de red global administrado basado en políticas declarativas (Core Network Policy). Permite definir segmentos aislados (Production, Development, SharedServices) a escala multirregión e híbrida desde un único documento centralizado, eliminando la sobrecarga operativa de coordinar y sincronizar tablas de ruteo complejas en múltiples Transit Gateways individuales.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** La malla de VPC peering inter-región no escala a múltiples cuentas y regiones, y los Security Groups por sí solos no aíslan los segmentos a nivel de enrutamiento troncal.
> - **Opción C:** Administrar manualmente mallas de Transit Gateways y sincronizar tablas de rutas con scripts o SSM en 4 regiones genera una complejidad operativa inmensa y propensa a desincronizaciones.
> - **Opción D:** Desplegar Network Firewall en cada VPC es extremadamente costoso y descentralizado; las restricciones de segmentación deben aplicarse a nivel de arquitectura de red WAN, no en cada VPC individual.
>
> **Trampa de examen:**
> Para segmentación y gobernanza de red WAN multirregión e híbrida declarativa desde un único documento de política: la respuesta es AWS Cloud WAN (Core Network con Segments).

---

## Pregunta 18 de 50: Arquitectura orientada a eventos multirregión con conmutación automática de buses

*Dominio 2 · Tarea: 2.4 — Diseñar estrategias para cumplir requerimientos de fiabilidad*

### Enunciado

A banking institution is designing an event-driven architecture that ingests financial transaction events from mobile applications. The architecture must run across us-east-1 and us-west-2 in an active-active configuration. If event ingestion in the primary Region degrades or experiences an outage, incoming events must automatically be ingested and routed in the secondary Region without requiring mobile clients to update their configuration. Which solution meets these requirements with the LEAST operational effort?

### Opciones de respuesta

- A. Deploy an Amazon API Gateway endpoint in both us-east-1 and us-west-2 writing events directly to a regional Amazon Kinesis Data Stream, and configure an Amazon Route 53 latency-based routing record pointing to both API Gateway endpoints.
- B. Create a custom Amazon EventBridge event bus in each Region. Configure a scheduled AWS Lambda function that periodically tests the primary event bus and updates Amazon Route 53 DNS records via the AWS SDK whenever failures are detected.
- C. Deploy an Amazon SQS queue in each Region behind a regional Application Load Balancer to receive mobile transaction events, and configure inter-region VPC peering to continuously synchronize queue state across both Regions.
- D. Create an Amazon EventBridge global endpoint spanning event buses in us-east-1 and us-west-2. Associate an Amazon Route 53 health check to automate failover between buses, and direct mobile clients to publish events to the global endpoint.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** D
>
> **Por qué es correcta:**
> Amazon EventBridge Global Endpoints proporciona un endpoint DNS administrado único y global. Monitorea la salud de la ingesta en la región primaria mediante un Route 53 health check y conmuta automáticamente el tráfico de eventos al bus de eventos de la región secundaria ante fallos, sin requerir cambios en el código de los clientes móviles ni lógica custom.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Route 53 por latencia distribuye tráfico por cercanía pero no realiza failover determinista de eventos sin caídas y requiere construir capas intermedias de ingesta en API Gateway.
> - **Opción B:** Construir funciones Lambda custom para comprobar la salud y modificar registros DNS es frágil, lento y añade sobrecarga operativa innecesaria frente a la característica nativa de Global Endpoints.
> - **Opción C:** Las colas SQS son estrictamente regionales y no pueden sincronizarse directamente sobre VPC peering sin código consumidor-productor bidireccional complejo.
>
> **Trampa de examen:**
> Para ingesta de eventos multirregión con conmutación automática por error gestionada y endpoint único para los clientes: usa Amazon EventBridge Global Endpoints.

---

## Pregunta 19 de 50: Caché de ultra-baja latencia con persistencia de datos en memoria para transacciones

*Dominio 2 · Tarea: 2.5 — Diseñar soluciones para cumplir objetivos de rendimiento*

### Enunciado

A gaming platform requires an in-memory data store for live player sessions and leaderboards. The data store must provide microsecond read latency and single-digit millisecond write latency, support complex data structures (sets, sorted sets, hashes), ensure zero data loss across Multi-AZ failures with transactional ACID durability, and support automatic failover. The company does not want to manage Redis replication lag or write append-only files (AOF) manually. Which service will meet these requirements?

### Opciones de respuesta

- A. Deploy Amazon MemoryDB for Redis with Multi-AZ enabled to provide microsecond read latency, sub-millisecond write latency, and durable in-memory storage backed by a Multi-AZ transactional log.
- B. Deploy Amazon ElastiCache for Memcached with Multi-AZ replication enabled across Availability Zones to cache player session state and power real-time sorted game leaderboards in memory.
- C. Deploy Amazon DynamoDB with DynamoDB Accelerator (DAX) in front of the database tables to provide native Redis-compatible sorted sets and microsecond write durability across Availability Zones.
- D. Deploy Amazon RDS for PostgreSQL configured with an in-memory tempfs storage engine across multiple Availability Zones to deliver microsecond session reads and durable leaderboard persistence.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** A
>
> **Por qué es correcta:**
> Amazon MemoryDB for Redis es una base de datos en memoria totalmente compatible con Redis que utiliza un registro transaccional distribuido multizona (Multi-AZ Transaction Log) para garantizar durabilidad ACID y consistencia sin pérdida de datos en failovers, combinando la velocidad en microsegundos de Redis con la durabilidad de una base de datos primaria.
>
> **Por qué fallan las demás opciones:**
> - **Opción B:** Memcached no soporta Multi-AZ ni replicación nativa de failover automático, ni tampoco estructuras de datos avanzadas como sorted sets o hashes.
> - **Opción C:** DAX solo almacena en caché lecturas de DynamoDB en memoria; no proporciona la API nativa de Redis ni sus tipos de datos complejos para tablas de clasificación (leaderboards con ZADD/ZRANGE).
> - **Opción D:** Montar PostgreSQL en tempfs en memoria destruye la durabilidad de los datos ante reinicios o fallos de instancias y no es una solución administrada para estructuras de datos de Redis.
>
> **Trampa de examen:**
> Diferencia clave: ElastiCache for Redis es un caché con persistencia secundaria (puede perder datos en failover); MemoryDB for Redis es una base de datos primaria en memoria con durabilidad transaccional ACID y cero pérdida de datos.

---

## Pregunta 20 de 50: Replicación asíncrona entre regiones para Amazon OpenSearch Service

*Dominio 2 · Tarea: 2.2 — Diseñar soluciones de continuidad de negocio*

### Enunciado

An online catalog application uses an Amazon OpenSearch Service domain in us-east-1 for search indexing and analytics. To meet business continuity standards, the company requires an active-standby disaster recovery solution in us-west-2 with an RPO of less than 15 minutes. The secondary domain must be continuously synchronized with index changes from the primary domain and must be capable of serving search queries immediately if the primary Region experiences an outage. Which solution should the solutions architect recommend?

### Opciones de respuesta

- A. Schedule hourly automated snapshots of the primary OpenSearch domain to an Amazon S3 bucket in us-east-1. Enable S3 Cross-Region Replication (CRR) to copy snapshots to us-west-2, and restore a new OpenSearch domain from the snapshot if a disaster occurs.
- B. Configure an Amazon Kinesis Data Firehose delivery stream in us-east-1 configured with dual destination endpoints that index and write all incoming catalog documents concurrently to both regional OpenSearch domains.
- C. Provision an Amazon OpenSearch Service domain in us-west-2 and establish a cross-cluster connection. Configure Cross-Cluster Replication (CCR) for the catalog indexes, monitor replication lag, and use follower indexes for immediate read failover.
- D. Deploy an AWS Lambda function triggered by Amazon CloudWatch Logs subscription filters to read newly indexed documents from the primary OpenSearch domain and re-index them asynchronously into the secondary domain.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** C
>
> **Por qué es correcta:**
> La replicación entre clústeres (Cross-Cluster Replication - CCR) de Amazon OpenSearch Service permite replicar índices de forma asíncrona y continua desde un clúster líder (leader) a un clúster seguidor (follower) en otra región con latencias de propagación de pocos segundos (RPO < 15 min). El clúster seguidor está activo y listo para atender consultas de búsqueda de inmediato ante una contingencia.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Restaurar snapshots de OpenSearch entre regiones toma horas (violando el RTO) y las copias horarias exceden el RPO requerido de 15 minutos.
> - **Opción B:** Dual writing con Firehose no garantiza la sincronización de actualizaciones de documentos ni eliminaciones efectuadas directamente en OpenSearch (produce discrepancias de índice).
> - **Opción D:** Construir funciones Lambda custom para sincronizar índices de OpenSearch añade enorme sobrecarga, es frágil y no escala con el volumen de datos de búsqueda.
>
> **Trampa de examen:**
> Para replicación continua de índices de búsqueda entre dominios de Amazon OpenSearch Service en distintas regiones con mínimo lag: usa Cross-Cluster Replication (CCR).

---


# Bloque 3: Dominio 3

## Pregunta 21 de 50: Cifrado masivo de volúmenes EBS en toda la organización sin disrupción

*Dominio 3 · Tarea: 3.1 — Determinar controles de seguridad para mejorar la seguridad general*

### Enunciado

A security audit across 80 accounts in AWS Organizations revealed hundreds of unencrypted Amazon EBS volumes. Corporate compliance requires that all existing and future EBS volumes must be encrypted at rest with a Customer Managed Key (CMK) in AWS KMS. Additionally, any attempt to launch an EC2 instance with an unencrypted volume must be blocked automatically. What combination of actions provides the MOST effective and automated solution?

### Opciones de respuesta

- A. Create an IAM policy attached to all IAM users and roles across all 80 accounts that denies ec2:RunInstances unless the Encrypted:true condition parameter is present. Manually detach, snapshot, and re-encrypt existing volumes during scheduled weekend windows.
- B. Enable default EBS encryption per Region across all accounts using Quick Setup with a regional KMS CMK. Attach an SCP denying ec2:RunInstances for unencrypted volumes, and use Systems Manager Automation to snapshot, encrypt, and replace existing volumes.
- C. Deploy AWS KMS key policies across all member accounts with explicit condition keys denying ec2:CreateVolume when encryption is disabled, and rely on Amazon Macie scheduled discovery jobs to detect and report unencrypted EBS volumes.
- D. Deploy an AWS Config organization rule detecting unencrypted EBS volumes and configure an automatic remediation action using Systems Manager Automation that immediately terminates any EC2 instance attached to an unencrypted volume.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** B
>
> **Por qué es correcta:**
> Habilitar 'EBS encryption by default' a nivel regional garantiza que todo nuevo volumen creado o adjunto se cifre automáticamente con la clave CMK seleccionada. El SCP previene que cualquier usuario intente desactivar la configuración o eludir el cifrado. Para volúmenes existentes, automatizar el flujo (snapshot -> copia cifrada con CMK -> nuevo volumen) mediante runbooks de Systems Manager Automation elimina el error humano y la disrupción.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Las políticas de IAM locales no impiden lanzamientos efectuados por roles automatizados o cuentas nuevas y la re-encriptación manual de cientos de volúmenes no escala.
> - **Opción C:** Macie analiza datos sensibles en Amazon S3, no configuraciones de volúmenes EBS ni cifrado en reposo.
> - **Opción D:** Terminar instancias EC2 abruptamente destruye datos en memoria y causa indisponibilidad catastrófica en aplicaciones de producción.
>
> **Trampa de examen:**
> Para forzar cifrado en EBS: Habilita 'EBS Encryption by Default' por región + SCP que bloquee volúmenes sin cifrar + SSM Automation para migrar volúmenes existentes.

---

## Pregunta 22 de 50: Optimización de base de datos relacional con agotamiento de conexiones

*Dominio 3 · Tarea: 3.2 — Determinar una vía para mejorar el rendimiento general*

### Enunciado

A microservices application running on AWS Lambda functions interacts with an Amazon Aurora PostgreSQL database. During sudden traffic spikes, hundreds of Lambda execution environments scale concurrently. The database experiences connection exhaustion (too many connections errors) and high CPU utilization, resulting in API timeouts. What is the MOST effective architectural improvement to resolve the connection bottlenecks?

### Opciones de respuesta

- A. Increase the max_connections parameter in the Aurora DB cluster parameter group to the maximum allowed value and vertically scale the DB instance class to a larger memory-optimized size.
- B. Migrate the microservices from AWS Lambda to Amazon EC2 instances running inside an Auto Scaling group with local application-level connection pooling configured in the web server tier.
- C. Deploy an Amazon DynamoDB table in front of Amazon Aurora to buffer all incoming SQL queries, and use a scheduled AWS Lambda cron function to flush pending transactions to Aurora.
- D. Deploy an Amazon RDS Proxy between the AWS Lambda functions and the Amazon Aurora PostgreSQL cluster, configuring all Lambda functions to connect to the RDS Proxy endpoint instead of the direct cluster endpoint.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** D
>
> **Por qué es correcta:**
> Amazon RDS Proxy es un proxy de base de datos totalmente administrado y de alta disponibilidad que agrupa y comparte conexiones (connection pooling) establecidas por miles de funciones Lambda concurrentes. Esto reduce drásticamente la sobrecarga de memoria y CPU en el motor Aurora, evitando los errores de 'too many connections' y manteniendo las transacciones estables.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Aumentar max_connections consume memoria RAM crítica del motor de base de datos; cuando miles de lambdas efímeras abren y cierran conexiones, el overhead de TLS handshake satura la CPU sin resolver la causa raíz.
> - **Opción B:** Abandonar arquitecturas serverless en Lambda para volver a servidores fijos en EC2 añade una enorme carga operativa de administración de infraestructura.
> - **Opción C:** Usar DynamoDB como búfer arbitrario para consultas relacionales requiere reescribir toda la lógica transaccional de la aplicación.
>
> **Trampa de examen:**
> Cuando funciones Lambda concurrentes saturan las conexiones de una base de datos RDS o Aurora ('Too many connections'): la solución canónica de AWS es Amazon RDS Proxy.

---

## Pregunta 23 de 50: Desacoplamiento del estado de sesión en aplicaciones web para escalado elástico

*Dominio 3 · Tarea: 3.3 — Determinar una vía para mejorar la fiabilidad general*

### Enunciado

A legacy web application runs on four Amazon EC2 instances behind an Application Load Balancer in a single Availability Zone. The application stores user session state locally in server memory. When an instance fails or CPU utilization spikes, users lose their shopping cart contents and are forced to log in again. What combination of actions will improve reliability and eliminate session loss with the LEAST operational overhead?

### Opciones de respuesta

- A. Refactor the application to store session state externally in an Amazon DynamoDB table or Amazon ElastiCache cluster, and deploy the EC2 instances across multiple Availability Zones inside an Auto Scaling group with target tracking policies.
- B. Enable sticky sessions (session affinity) on the Application Load Balancer target group, increase the idle timeout to 3600 seconds, and launch two additional EC2 instances inside the same Availability Zone to absorb load.
- C. Configure Amazon Elastic Block Store (EBS) Multi-Attach on a Provisioned IOPS io2 volume and mount it across all four EC2 instances to share the in-memory session state file system across the web tier.
- D. Use AWS Application Migration Service (AWS MGN) to consolidate the four EC2 instances into a single high-memory bare-metal EC2 instance offering 99.99% hardware reliability without modifying session handling.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** A
>
> **Por qué es correcta:**
> Extraer el estado de la sesión de la memoria local hacia un almacén externo y distribuido (como Amazon DynamoDB o Amazon ElastiCache) hace que los servidores web sean completamente sin estado (stateless). Esto permite que el Auto Scaling group agregue o retire instancias en múltiples AZs dinámicamente sin que ningún usuario pierda su sesión si una máquina se cae.
>
> **Por qué fallan las demás opciones:**
> - **Opción B:** Sticky sessions en el balanceador ata al usuario a una instancia específica; si esa instancia falla, la sesión en memoria se destruye de todos modos y mantener una sola AZ no provee alta disponibilidad.
> - **Opción C:** EBS Multi-Attach no comparte memoria RAM y requiere sistemas de archivos de clúster complejos; no está diseñado para sesiones web concurrentes.
> - **Opción D:** Escalar verticalmente a una sola máquina gigante crea un único punto de fallo (SPOF) catastrófico y no mejora la resiliencia arquitectónica.
>
> **Trampa de examen:**
> Para alta disponibilidad en aplicaciones web con sesiones de usuario: haz la capa web stateless moviendo la sesión a Amazon ElastiCache o DynamoDB y coloca las instancias en Auto Scaling Multi-AZ.

---

## Pregunta 24 de 50: Optimización de costos de cómputo a gran escala con AWS Compute Optimizer

*Dominio 3 · Tarea: 3.4 — Determinar una vía para mejorar la rentabilidad*

### Enunciado

An enterprise operates 2,000 Amazon EC2 instances, 500 EBS volumes, and 300 Lambda functions across 50 accounts in AWS Organizations. The cloud operations team suspects widespread over-provisioning. The FinOps team requires an automated solution to analyze historical utilization metrics, receive rightsizing recommendations for instances, storage, and serverless functions, and export the findings centrally for executive reporting without installing complex third-party monitoring agents. Which solution meets these requirements?

### Opciones de respuesta

- A. Deploy custom Python scripts on cron schedules in every member account that invoke the EC2 DescribeInstances and CloudWatch GetMetricStatistics APIs, calculate average utilization, and store JSON reports in a central S3 bucket.
- B. Configure Amazon CloudWatch anomaly detection bands on every EC2 instance CPU metric across all 50 accounts and set up CloudWatch alarms that trigger AWS Lambda functions to stop underutilized instances.
- C. Enable AWS Compute Optimizer in the management account for the entire AWS Organization, configure automated export of recommendations to a central Amazon S3 bucket in a FinOps account, and visualize findings in Amazon QuickSight.
- D. In AWS Cost Explorer, manually generate monthly Rightsizing Recommendations Reports for each of the 50 individual member accounts, download the CSV spreadsheets, and aggregate the findings locally.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** C
>
> **Por qué es correcta:**
> AWS Compute Optimizer se integra con AWS Organizations para analizar automáticamente el historial de métricas de CloudWatch de EC2, EBS y Lambda sin instalar agentes adicionales (aunque el CloudWatch Agent añade métricas de memoria). Permite exportar recomendaciones centralizadas de optimización de tamaño hacia Amazon S3 para análisis avanzado en QuickSight con el menor esfuerzo.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Escribir y mantener scripts personalizados que consultan APIs de telemetría en 50 cuentas añade una carga operativa y costos de desarrollo innecesarios frente al servicio nativo de AWS.
> - **Opción B:** Detener instancias mediante alarmas de anomalías puede apagar servidores de producción durante fluctuaciones normales de carga sin realizar un análisis de optimización de tallas.
> - **Opción D:** Descargar reportes manuales en CSV de 50 cuentas individuales consume horas de trabajo humano y carece de automatización y escalabilidad.
>
> **Trampa de examen:**
> Para recomendaciones automáticas de rightsizing de EC2, EBS y Lambda a nivel de toda la organización: habilita AWS Compute Optimizer en la cuenta de gestión y exporta los datos a S3.

---

## Pregunta 25 de 50: Gestión automatizada de parches en flotas híbridas con AWS Systems Manager

*Dominio 3 · Tarea: 3.5 — Determinar una vía para mejorar la excelencia operativa*

### Enunciado

An enterprise manages a hybrid fleet of 600 Linux and Windows servers operating on-premises and across several AWS Regions. Security governance mandates that critical operating system security patches must be scanned weekly and applied during a monthly 4-hour maintenance window. Servers failing patch compliance must be automatically reported. The solution must not require VPN connectivity back to on-premises servers for management. Which solution provides this capability with the LEAST ongoing overhead?

### Opciones de respuesta

- A. Deploy Ansible Tower on an Amazon EC2 instance in a public subnet. Install OpenSSH on all Windows and Linux on-premises servers and execute automated OS patch playbooks over the public Internet.
- B. Install the SSM Agent on all EC2 and on-premises servers using hybrid activations. Configure Systems Manager Patch Manager with custom Linux and Windows baselines, schedule Maintenance Windows, and monitor results in the Compliance dashboard.
- C. Use AWS Systems Manager Run Command to manually execute shell scripts and PowerShell update commands across all 600 Linux and Windows instances during the first weekend of every month.
- D. Deploy AWS CodeDeploy agents on all on-premises servers and EC2 instances, create deployment groups separated by operating system, and push OS security patch packages continuously via AWS CodePipeline.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** B
>
> **Por qué es correcta:**
> AWS Systems Manager Patch Manager soporta flotas híbridas mediante activación híbrida del agente SSM (que se comunica de salida vía HTTPS hacia los endpoints de SSM sin requerir VPNs ni puertos de entrada abiertos). Las Patch Baselines definen qué parches aprobar según severidad, y Maintenance Windows automatiza la ventana mensual de 4 horas registrando el estado de cumplimiento en un dashboard unificado.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Abrir puertos SSH a través de Internet público para servidores Windows y Linux es una vulnerabilidad de seguridad inaceptable y requiere mantener servidores Ansible.
> - **Opción C:** Ejecutar Run Command manualmente cada mes introduce dependencia de intervención humana, propensión a olvidos y sobrecarga operativa.
> - **Opción D:** AWS CodeDeploy está diseñado para desplegar código de aplicaciones (artefactos de software), no para evaluar dependencias de parches del sistema operativo y baselines de seguridad.
>
> **Trampa de examen:**
> Para parches y cumplimiento de SO en flotas híbridas (EC2 + On-premises) sin puertos abiertos de entrada: usa AWS Systems Manager Patch Manager + Hybrid Activations + Maintenance Windows.

---

## Pregunta 26 de 50: Detección y contención automatizada de amenazas con Amazon GuardDuty

*Dominio 3 · Tarea: 3.1 — Determinar controles de seguridad para mejorar la seguridad general*

### Enunciado

A financial company operates 70 AWS accounts in AWS Organizations. The company must implement continuous intelligent threat detection across all accounts that can analyze VPC Flow Logs, CloudTrail logs, DNS query logs, and Amazon EKS audit logs. If an EC2 instance or IAM credential is confirmed to be compromised (e.g. communicating with known cryptocurrency mining pools or command-and-control servers), the compromised resource must be isolated automatically within minutes. Which solution fulfills these requirements with the LEAST operational overhead?

### Opciones de respuesta

- A. In each of the 70 accounts, deploy Amazon OpenSearch Service to ingest VPC Flow Logs and CloudTrail logs, and run custom Python query scripts to compare source IP addresses against open-source threat intelligence lists.
- B. Enable Amazon Macie across all 70 member accounts and configure an AWS Lambda function triggered by Macie findings to immediately stop EC2 instances whenever sensitive data exposure is detected.
- C. Deploy AWS WAF in each member account and configure custom rate-based rules on all VPCs to block IP addresses generating abnormal outbound HTTP or DNS traffic patterns.
- D. Designate a security account as GuardDuty delegated administrator with auto-enable for new accounts. Route high-severity findings via EventBridge to an AWS Step Functions workflow that quarantines the instance security group and revokes IAM sessions.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** D
>
> **Por qué es correcta:**
> Amazon GuardDuty analiza automáticamente múltiples fuentes de telemetría (CloudTrail, VPC Flow Logs, DNS logs, EKS audit logs) utilizando machine learning y threat intelligence sin necesidad de agentes. La administración delegada centraliza todos los hallazgos en la cuenta de seguridad. Al conectar los hallazgos de alta severidad con EventBridge y Step Functions, se logra contención y aislamiento automático inmediato (seguridad reactiva) sin código de telemetría propio.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Ingerir y comparar logs manualmente en OpenSearch requiere programar reglas, mantener listas de reputación y acarrea un inmenso costo operativo y de almacenamiento.
> - **Opción B:** Amazon Macie detecta datos confidenciales (PII, tarjetas de crédito) en Amazon S3; no detecta tráfico de minería de criptomonedas ni compromisos de instancias EC2 o credenciales.
> - **Opción C:** AWS WAF inspecciona peticiones HTTP/S entrantes en CloudFront, ALBs o API Gateway; no analiza DNS logs, VPC Flow Logs ni conexiones salientes de instancias EC2 comprometidas.
>
> **Trampa de examen:**
> Para detección inteligente y gestionada de anomalías en DNS, VPC Flow Logs y CloudTrail con auto-enablement en Organizations: usa Amazon GuardDuty con Delegated Administrator + EventBridge para auto-remediación.

---

## Pregunta 27 de 50: Diagnóstico de latencia en microservicios distribuidos con AWS X-Ray

*Dominio 3 · Tarea: 3.2 — Determinar una vía para mejorar el rendimiento general*

### Enunciado

An online retail application is built using a microservices architecture running across Amazon ECS, AWS Lambda, and Amazon DynamoDB. Customers complain that checkout requests intermittently take over 10 seconds to complete. The engineering team has review CloudWatch metrics for each service, but cannot determine which specific microservice, external API call, or database query is causing the latency spike within the distributed transaction. How should the solutions architect resolve this visibility gap?

### Opciones de respuesta

- A. Instrument microservices with AWS X-Ray SDK or AWS Distro for OpenTelemetry (ADOT), enable active tracing on Lambda and ECS tasks, and analyze the X-Ray Service Map and traces to pinpoint downstream latency bottlenecks.
- B. Increase the provisioned read and write capacity units on all Amazon DynamoDB tables to 10,000 RCU/WCU and enable DynamoDB Streams to isolate database throttling across microservices.
- C. Enable Amazon CloudWatch Detailed Monitoring at 1-minute resolution on all underlying EC2 container hosts and configure VPC Flow Logs with 1-minute aggregation intervals across all subnets.
- D. Configure Amazon CloudWatch Synthetics canaries to send simulated checkout requests every minute and archive full HTTP response codes and headers inside a central Amazon S3 bucket.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** A
>
> **Por qué es correcta:**
> AWS X-Ray (y AWS Distro for OpenTelemetry) está diseñado específicamente para rastreo distribuido (distributed tracing). Al propagar el encabezado de trazabilidad a través de microservicios, Lambda y llamadas a DynamoDB, genera un Service Map visual interactivo que desglosa el tiempo invertido en cada segmento y subsegmento, identificando con precisión la causa raíz de la latencia.
>
> **Por qué fallan las demás opciones:**
> - **Opción B:** Aumentar capacidad en DynamoDB es costoso y no resuelve el problema si la lentitud reside en un microservicio de ECS, una llamada a un API de pago externo o contención de bloqueos.
> - **Opción C:** Detailed Monitoring y VPC Flow Logs solo muestran métricas de servidor y paquetes IP a nivel de red; no rastrean transacciones de aplicación distribuidas.
> - **Opción D:** CloudWatch Synthetics canaries confirman que hay lentitud desde el punto de vista del usuario, pero no desglosan qué componente interno dentro del backend generó la demora de 10 segundos.
>
> **Trampa de examen:**
> Para diagnosticar cuellos de botella y latencia oculta en llamadas entre microservicios distribuidos: la herramienta nativa es AWS X-Ray (Distributed Tracing / Service Map).

---

## Pregunta 28 de 50: Optimización de ciclo de vida de almacenamiento en Amazon S3 para analítica

*Dominio 3 · Tarea: 3.4 — Determinar una vía para mejorar la rentabilidad*

### Enunciado

An analytics platform ingests 50 TB of telemetry log files daily into an Amazon S3 bucket. Millions of raw files are uploaded via multipart uploads. The data is queried intensively using Amazon Athena during the first 7 days. Between day 8 and day 90, the data is accessed only once or twice a month, but queries still require retrieval times within seconds. After 90 days, the data must be preserved for 7 years for compliance and can tolerate retrieval times of several hours. What S3 Lifecycle configuration will achieve the HIGHEST cost savings?

### Opciones de respuesta

- A. Keep telemetry files in S3 Standard for 7 days, transition objects to S3 Standard-IA at day 8 and to S3 Glacier Flexible Retrieval at day 90, and configure a lifecycle rule to abort incomplete multipart uploads after 7 days.
- B. Keep telemetry files in S3 Standard for 90 days, transition objects directly to S3 Glacier Deep Archive at day 91, and run a scheduled AWS CLI script to manually delete incomplete multipart uploads.
- C. Keep telemetry files in S3 Standard for 7 days, transition objects to S3 Glacier Instant Retrieval at day 8 and to S3 Glacier Deep Archive at day 90, and configure an S3 Lifecycle rule to abort incomplete multipart uploads after 7 days.
- D. Transition all incoming telemetry objects immediately upon ingestion to S3 Glacier Instant Retrieval, and enable S3 Object Lock in compliance mode with a mandatory 7-year retention period.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** C
>
> **Por qué es correcta:**
> S3 Glacier Instant Retrieval proporciona acceso en milisegundos con un costo de almacenamiento significativamente menor que Standard-IA para datos que se consultan raramente (1-2 veces al mes). A los 90 días, S3 Glacier Deep Archive es la clase de almacenamiento más económica para retención de largo plazo donde las horas de recuperación son aceptables. Abortar subidas multiparte incompletas elimina gigabytes de fragmentos ocultos que generan cargos innecesarios.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** S3 Glacier Flexible Retrieval es más caro que Glacier Deep Archive para retención a 7 años, y S3 Standard-IA tiene un costo de almacenamiento mayor que Glacier Instant Retrieval.
> - **Opción B:** Mantener datos en S3 Standard durante 90 días cuando casi no se consultan después del día 7 es muy costoso, y la limpieza manual con CLI de subidas multiparte no es automatizada.
> - **Opción D:** Glacier Instant Retrieval cobra una tarifa de recuperación por GB; usarlo durante los primeros 7 días cuando se realizan consultas masivas en Athena incrementaría exponencialmente los costos de lectura.
>
> **Trampa de examen:**
> Acceso raro pero que requiere respuesta en milisegundos: S3 Glacier Instant Retrieval. Archivo a largo plazo con recuperación en horas: S3 Glacier Deep Archive. Nunca olvides abortar subidas multiparte incompletas.

---

## Pregunta 29 de 50: Protección de DNS saliente contra exfiltración con Route 53 Resolver DNS Firewall

*Dominio 3 · Tarea: 3.3 — Determinar una vía para mejorar la fiabilidad general*

### Enunciado

A security audit identifies that EC2 instances in an application VPC could be leveraged by attackers to exfiltrate proprietary source code using DNS tunneling techniques or resolve malicious domain names. The company already inspects HTTP/S traffic, but needs a managed solution specifically to monitor and block malicious outbound DNS queries made to the Route 53 Resolver (AmazonProvidedDNS) with the LEAST administrative effort. Which solution should the company implement?

### Opciones de respuesta

- A. Deploy custom DNS forwarders on EC2 instances running dnsmasq across Availability Zones. Point the VPC DHCP option set to these EC2 proxies and maintain regex domain blocklists in local configuration files.
- B. Configure Amazon Route 53 Resolver DNS Firewall, create a rule group utilizing AWS Managed Domain Lists (MalwareDomains and BotnetCommandandControlDomains) with the BLOCK action, and associate it with the VPC.
- C. Configure an AWS WAF Web ACL with rate-based and domain inspection rules and associate the Web ACL directly with the Amazon Route 53 Private Hosted Zone serving the application VPC.
- D. Modify all Security Groups attached to application EC2 instances inside the VPC to explicitly deny outbound UDP and TCP network traffic on port 53 toward any internal or external destination.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** B
>
> **Por qué es correcta:**
> Route 53 Resolver DNS Firewall es la característica nativa de AWS para inspeccionar y filtrar consultas DNS salientes realizadas al resolver de VPC (IP .2). Las listas de dominios administradas por AWS (AWS Managed Domain Lists) protegen automáticamente contra malware, botnets y tunelización DNS sin necesidad de que los administradores mantengan listas manuales de dominios maliciosos.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Desplegar servidores dnsmasq autogestionados en EC2 añade complejidad, mantenimiento de parches y puntos únicos de fallo.
> - **Opción C:** AWS WAF opera en capas 7 HTTP/HTTPS; no puede asociarse a zonas privadas de Route 53 ni inspecciona consultas DNS a nivel de protocolo UDP/TCP 53.
> - **Opción D:** Bloquear el puerto 53 en Security Groups no afecta las consultas dirigidas al Route 53 Resolver (AmazonProvidedDNS en la IP base de la VPC +2), ya que ese tráfico está explícitamente exento de las reglas de SG en la VPC.
>
> **Trampa de examen:**
> Para bloquear exfiltración por DNS y resolución de dominios maliciosos en consultas al resolver de VPC: usa Route 53 Resolver DNS Firewall con AWS Managed Domain Lists.

---

## Pregunta 30 de 50: Gobernanza centralizada de cumplimiento con AWS Config Conformance Packs

*Dominio 3 · Tarea: 3.5 — Determinar una vía para mejorar la excelencia operativa*

### Enunciado

An enterprise operates 100 AWS accounts in AWS Organizations. Corporate governance mandates a baseline of 35 security rules (such as enforcing MFA, disallowing public S3 buckets, requiring encrypted volumes, and checking IAM password policies) that must be deployed and continuously enforced in every account and Region. Creating and updating these rules individually across all accounts has caused configuration drift and operational overhead. Which solution allows the enterprise to package, deploy, and manage this compliance baseline as a single entity across all accounts?

### Opciones de respuesta

- A. Write a custom Python script using the Boto3 SDK that iterates through all 100 member accounts and creates the 35 rules individually using the PutConfigRule API, scheduled daily via AWS Lambda.
- B. Create a Service Control Policy (SCP) containing 35 explicit deny statements enforcing resource compliance parameters, and attach the SCP directly to the organization root in AWS Organizations.
- C. Deploy AWS CloudTrail organization trails across all 100 accounts and configure 35 Amazon CloudWatch metric filters with alarms that trigger email notifications via Amazon SNS on non-compliant API calls.
- D. Author an AWS Config Conformance Pack containing the 35 managed rules and remediation actions in a YAML template, and deploy it as an Organization Conformance Pack from the management or delegated admin account.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** D
>
> **Por qué es correcta:**
> Un AWS Config Conformance Pack permite empaquetar una colección de reglas de AWS Config y acciones de remediación en un único documento YAML. Cuando se despliega como un 'Organization Conformance Pack', se aplica de forma uniforme y declarativa a todas las cuentas miembros de la organización (incluyendo cuentas creadas en el futuro), eliminando el desvío de configuración con una sola entidad gestionable.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Scripts en Lambda iterando 100 cuentas con APIs son frágiles, no detectan desvíos en tiempo real y añaden sobrecarga de mantenimiento de código.
> - **Opción B:** Las SCPs son controles preventivos que deniegan APIs de IAM/AWS; no pueden evaluar si una base de datos preexistente cumple políticas complejas de contraseñas ni sustituyen las reglas de auditoría de Config.
> - **Opción C:** Metric filters en CloudWatch solo alertan ante eventos de logs; no auditan el estado continuo de configuración de los recursos ni ejecutan remediación.
>
> **Trampa de examen:**
> Para empaquetar, versionar y desplegar un conjunto homogéneo de reglas de auditoría y remediación de AWS Config en toda una organización: usa AWS Config Organization Conformance Packs.

---


# Bloque 4: Dominio 4

## Pregunta 31 de 50: Descubrimiento exhaustivo y mapeo de dependencias para migración

*Dominio 4 · Tarea: 4.1 — Seleccionar cargas de trabajo para migración*

### Enunciado

A manufacturing enterprise plans to migrate 400 on-premises physical and virtual servers to AWS. The infrastructure team has undocumented dependencies between applications and databases. To plan migration waves accurately, the enterprise must collect detailed server utilization metrics (CPU, RAM, disk I/O) and network connection data between servers. What is the MOST effective approach to discover servers and map dependencies with the least manual effort?

### Opciones de respuesta

- A. Deploy the AWS Application Discovery Agent on all 400 servers to collect performance data and network histories, and use AWS Migration Hub Network Diagram and Grouping tools to map dependencies into waves.
- B. Deploy the AWS Application Migration Service (AWS MGN) replication agent on all 400 on-premises servers and immediately initiate continuous block-level data replication to staging volumes in AWS.
- C. Deploy the AWS Migration Evaluator collector appliance on-premises to gather server inventory, estimate monthly AWS cloud operating costs, and generate executive Total Cost of Ownership business cases.
- D. Export VMware vCenter inventory reports into Excel spreadsheets and manually cross-reference server IP addresses and port bindings using netstat command outputs collected from each host.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** A
>
> **Por qué es correcta:**
> AWS Application Discovery Agent (basado en agente) captura configuraciones de hardware, rendimiento en tiempo real y, crucialmente, las conexiones de red entrantes y salientes (network dependencies) entre servidores. Integrado con AWS Migration Hub, permite visualizar dependencias y agrupar servidores interconectados en olas de migración lógicas sin riesgo de romper dependencias ocultas.
>
> **Por qué fallan las demás opciones:**
> - **Opción B:** Application Migration Service (MGN) es la herramienta de ejecución de migración a nivel de bloques; ejecutar replicación masiva sin haber planificado dependencias y requerimientos de red genera fallos de corte.
> - **Opción C:** Migration Evaluator se centra en el modelo financiero de costos (TCO y Business Case); no realiza mapeo detallado de conexiones de red entre procesos.
> - **Opción D:** El análisis manual con hojas de cálculo y netstat en 400 servidores es sumamente propenso a errores humanos, no captura picos estacionales y consume meses de trabajo.
>
> **Trampa de examen:**
> Para mapear dependencias de red profundas entre servidores on-premises previo a la migración: usa AWS Application Discovery Service en modo basado en agente (Agent-based) integrado con Migration Hub.

---

## Pregunta 32 de 50: Migración heterogénea de base de datos a gran escala hacia Amazon Aurora

*Dominio 4 · Tarea: 4.2 — Determinar el enfoque de migración óptimo*

### Enunciado

A banking company wants to migrate an on-premises 15 TB Microsoft SQL Server database to Amazon Aurora PostgreSQL to eliminate expensive commercial licensing costs. The database undergoes continuous transactions 24/7. The cutover window must not exceed 15 minutes of downtime, and stored procedures and complex database schemas must be converted to PostgreSQL equivalents. Which migration approach satisfies these requirements?

### Opciones de respuesta

- A. Take a full SQL Server native backup (.bak), upload it to Amazon S3, restore it into an Amazon RDS for SQL Server instance, and then export and convert the database tables using pg_dump.
- B. Use AWS Application Migration Service (AWS MGN) to lift-and-shift the underlying Windows Server and SQL Server virtual machine to Amazon EC2, and change the database engine type in the EC2 console.
- C. Use AWS SCT to convert the SQL Server schema, triggers, and stored procedures to PostgreSQL and apply them to Aurora. Then run AWS DMS with full load and CDC, and switch the application endpoint during the 15-minute cutover.
- D. Export all SQL Server tables to flat CSV files, upload the compressed files to an Amazon S3 bucket, and use the aws_s3 PostgreSQL extension to bulk import the historical data directly into Amazon Aurora.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** C
>
> **Por qué es correcta:**
> Esta es una migración heterogénea (motores distintos: SQL Server a PostgreSQL). AWS SCT convierte esquemas, funciones y procedimientos almacenados entre motores incompatibles. Posteriormente, AWS DMS realiza la carga inicial de los 15 TB y mantiene la sincronización continua mediante Change Data Capture (CDC) mientras la base sigue en producción, permitiendo cambiar el endpoint en menos de 15 minutos sin pérdida de datos.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** La restauración nativa de backups .bak en RDS solo produce bases de datos SQL Server, no migra hacia PostgreSQL ni reduce costos de licencias.
> - **Opción B:** AWS MGN replica servidores a nivel de bloque hacia EC2 manteniendo el mismo sistema operativo y motor SQL Server sin convertirlo a Aurora PostgreSQL.
> - **Opción D:** Exportar e importar 15 TB en archivos CSV detiene la producción o pierde todos los cambios generados durante la exportación (sin CDC), violando el corte de 15 minutos.
>
> **Trampa de examen:**
> Migración heterogénea de base de datos (ej. SQL Server/Oracle hacia PostgreSQL/MySQL): siempre requiere la combinación AWS SCT (conversión de esquemas/código) + AWS DMS (Full load + CDC para corte sin downtime).

---

## Pregunta 33 de 50: Migración masiva de almacenamiento de archivos NAS con AWS DataSync

*Dominio 4 · Tarea: 4.2 — Determinar el enfoque de migración óptimo*

### Enunciado

An enterprise needs to migrate 500 TB of file shares hosted on an on-premises NetApp NAS storage array to Amazon FSx for Windows File Server. The migration must preserve all NTFS access control lists (ACLs), ownership metadata, and timestamps. The data transfer must happen over a dedicated 1 Gbps AWS Direct Connect connection, but the transfer must not saturate the link during business hours (8 AM to 6 PM). Which solution meets these requirements with the LEAST operational effort?

### Opciones de respuesta

- A. Deploy an AWS DataSync agent VM on-premises and configure a DataSync task from the SMB share to Amazon FSx for Windows File Server, preserving permissions, ownership, and timestamps with bandwidth throttling enabled.
- B. Order five AWS Snowball Edge Storage Optimized devices, copy the 500 TB of file shares onto the Snowball devices locally using standard rsync scripts, and ship the devices to AWS for import.
- C. Mount the on-premises NetApp SMB share onto a high-network Amazon EC2 Windows instance in AWS over Direct Connect, and execute scheduled Robocopy PowerShell scripts to copy files continuously.
- D. Set up an AWS Storage Gateway File Gateway appliance on-premises, repoint corporate applications to the gateway to replicate files to Amazon S3, and then copy the data from S3 to Amazon FSx.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** A
>
> **Por qué es correcta:**
> AWS DataSync está optimizado específicamente para transferencias masivas de datos hacia AWS hasta 10 veces más rápido que herramientas de código abierto. Preserva de forma nativa los metadatos de archivos de Windows (NTFS ACLs, timestamps, atributos) y permite programar cuotas de ancho de banda (bandwidth throttling) para no saturar el circuito Direct Connect en horario laboral.
>
> **Por qué fallan las demás opciones:**
> - **Opción B:** Enviar dispositivos Snowball no permite actualización incremental en línea y requiere detener escrituras durante el envío físico para evitar desincronizaciones.
> - **Opción C:** Robocopy sobre Direct Connect carece de aceleración de red, validación de integridad automática y requiere supervisar y reiniciar scripts manuales ante cortes.
> - **Opción D:** Storage Gateway File Gateway conecta con Amazon S3, no directamente con FSx for Windows File Server preservando las ACLs avanzadas de Active Directory de manera nativa sin pasos adicionales.
>
> **Trampa de examen:**
> Para migrar servidores de archivos (NFS/SMB) a AWS (EFS/FSx/S3) preservando metadatos (ACLs, timestamps) con aceleración y límites de ancho de banda: la herramienta canónica es AWS DataSync.

---

## Pregunta 34 de 50: Modernización de monolito .NET a contenedores serverless en Linux

*Dominio 4 · Tarea: 4.3 — Determinar una nueva arquitectura cloud para cargas existentes*

### Enunciado

A company runs a monolithic .NET Framework application on Windows Server 2012 R2 virtual machines in an on-premises data center. The operating system has reached End of Support. The company wants to modernize the application to .NET Core/8 to run on Linux containers, eliminate Windows licensing costs, and avoid managing server infrastructure. Which migration and modernization pathway should the solutions architect recommend?

### Opciones de respuesta

- A. Use AWS Application Migration Service (AWS MGN) to replicate the Windows Server 2012 R2 virtual machines to Amazon EC2 instances running Windows Server 2022 inside an Auto Scaling group.
- B. Use AWS App2Container (A2C) to containerize the legacy .NET Framework application as a Windows container image and deploy it onto Amazon EC2 Windows nodes managed by an Auto Scaling group.
- C. Package the existing .NET Framework application binaries and lift-and-shift the workloads directly to AWS Elastic Beanstalk utilizing the managed Windows Server IIS platform configuration.
- D. Use AWS Microservice Extractor for .NET and AWS Toolkit to port the code to .NET Core on Linux, package it as a Docker container in Amazon ECR, and deploy it on Amazon ECS with AWS Fargate.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** D
>
> **Por qué es correcta:**
> Portar el código a .NET moderno (.NET Core/8) permite ejecutar la aplicación sobre Linux, erradicando por completo el costo de licencias de Windows Server. Desplegar los contenedores en Amazon ECS con el tipo de lanzamiento AWS Fargate elimina la gestión de servidores físicos o virtuales (serverless), cumpliendo plenamente los objetivos de modernización y ahorro.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Rehost a Windows Server en EC2 no moderniza el código, perpetúa los costos de licencias de Windows y mantiene la sobrecarga de administración de servidores.
> - **Opción B:** Contenedores Windows en EC2 requieren seguir pagando licencias de Windows Server y no eliminan la gestión de la infraestructura EC2.
> - **Opción C:** Elastic Beanstalk con Windows Server mantiene la dependencia del sistema operativo Windows y sus licencias comerciales.
>
> **Trampa de examen:**
> Modernizar aplicaciones .NET heredadas para eliminar licencias de Windows: Portar a .NET Core/8 sobre contenedores Linux en AWS Fargate (ECS o EKS).

---

## Pregunta 35 de 50: Transferencia masiva de 2 PB fuera de banda hacia almacenamiento de archivo profundo

*Dominio 4 · Tarea: 4.2 — Determinar el enfoque de migración óptimo*

### Enunciado

A media archive facility must migrate 2 PB of historical video recordings from an on-premises tape and disk library to AWS within a strict deadline of 4 weeks. The facility has a shared 1 Gbps Internet connection that cannot be used for more than 20% of its capacity. The video files are write-once and will rarely be accessed, but must be retained indefinitely for legal preservation. What is the MOST cost-effective and timely migration strategy?

### Opciones de respuesta

- A. Order multiple AWS Snowball Edge Storage Optimized devices, copy the 2 PB of video files locally using the S3 adapter, and ship the devices to AWS for direct import into Amazon S3 Glacier Deep Archive.
- B. Compress the historical video recordings locally and upload them over the existing 1 Gbps corporate Internet connection directly into an Amazon S3 bucket using parallel AWS DataSync transfer tasks.
- C. Order an AWS Snowcone portable edge device, copy subsets of the 2 PB video archive onto the device, and transfer the files continuously in rotating batches over the 4-week migration window.
- D. Provision a dedicated 100 Gbps AWS Direct Connect circuit to the nearest AWS location and stream the 2 PB of archival video files over SFTP using AWS Transfer Family.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** A
>
> **Por qué es correcta:**
> Transferir 2 PB a través de un enlace de 1 Gbps limitado al 20% (200 Mbps) tomaría más de 2.5 años. Usar múltiples dispositivos físicos AWS Snowball Edge Storage Optimized (80 TB utilizables por dispositivo) permite cargar los datos a velocidades de red local (10/25 Gbps) y transportarlos físicamente en pocos días, cargándolos directamente en la clase más barata del mercado: S3 Glacier Deep Archive (aprox. $0.00099 por GB/mes).
>
> **Por qué fallan las demás opciones:**
> - **Opción B:** El ancho de banda disponible es insuficiente por órdenes de magnitud; violaría la fecha límite de 4 semanas por años de retraso.
> - **Opción C:** AWS Snowcone solo tiene 8 TB de capacidad utilizable; se necesitarían más de 250 envíos de Snowcone, lo cual es inviable operativa y logísticamente para 2 PB.
> - **Opción D:** Aprovisionar un enlace Direct Connect de 100 Gbps tarda meses de coordinación con proveedores de telecomunicaciones y tiene costos astronómicos injustificables para un archivo frío.
>
> **Trampa de examen:**
> Para mover Petabytes con ancho de banda de red limitado y plazos estrictos: la solución física es AWS Snowball Edge hacia S3 Glacier Deep Archive.

---

## Pregunta 36 de 50: Migración masiva de servidores virtuales con AWS Application Migration Service (MGN)

*Dominio 4 · Tarea: 4.2 — Determinar el enfoque de migración óptimo*

### Enunciado

A corporate enterprise plans to migrate 300 on-premises virtual machines running a mix of Linux and Windows to AWS. The enterprise requires an automated lift-and-shift solution that minimizes downtime during the final cutover (less than 10 minutes per server). The solution must perform continuous block-level data replication over TLS without disrupting production workloads during the initial data synchronization phase. Which service should be used?

### Opciones de respuesta

- A. AWS Server Migration Service (SMS), scheduling incremental snapshot replications of VMware virtual machines to convert them into Amazon Machine Images.
- B. AWS Application Migration Service (AWS MGN), installing the replication agent for continuous block-level synchronization and non-disruptive cutover testing.
- C. AWS DataSync, deploying on-premises agents to synchronize operating system root volumes and application binaries over the network to Amazon EC2.
- D. AWS Backup with gateway appliances, taking scheduled daily VMware virtual machine snapshots and restoring them into EC2 instances during cutover.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** B
>
> **Por qué es correcta:**
> AWS Application Migration Service (AWS MGN) es el servicio estándar principal recomendado por AWS para migraciones lift-and-shift (rehost). Instala un agente ligero en cada servidor que replica cambios a nivel de bloque en segundo plano de manera continua y comprimida. En el momento del cutover final, solo se aplican los últimos bloques deltas, permitiendo un tiempo de inactividad de solo unos pocos minutos.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** AWS Server Migration Service (SMS) es una herramienta heredada (deprecated) basada en snapshots periódicos que causaba mayores ventanas de corte y fue reemplazada oficialmente por AWS MGN.
> - **Opción C:** AWS DataSync está diseñado para migrar sistemas de archivos compartidos (NFS/SMB/S3), no para replicar sistemas operativos completos de servidores en ejecución a nivel de bloques.
> - **Opción D:** AWS Backup es para copias de seguridad de recuperación ante desastres, no para orquestar cutovers de migración con pruebas y conversión de drivers para EC2.
>
> **Trampa de examen:**
> Para migraciones de servidores Lift-and-Shift (Rehost) con replicación continua a nivel de bloque y mínimo tiempo de corte: la herramienta oficial de AWS siempre es AWS Application Migration Service (AWS MGN).

---

## Pregunta 37 de 50: Evaluación financiera inicial y TCO para migración con AWS Migration Evaluator

*Dominio 4 · Tarea: 4.1 — Seleccionar cargas de trabajo para migración*

### Enunciado

An enterprise CIO wants to understand the total cost of ownership (TCO) and business case for migrating 1,200 on-premises servers to AWS. The leadership team needs visibility into potential cost savings comparing existing on-premises hardware provisioning with AWS optimized compute instances, taking into account actual historical CPU and RAM utilization rather than allocated capacity, along with Microsoft licensing optimization (BYOL vs license-included). Which service is designed specifically to generate this assessment?

### Opciones de respuesta

- A. AWS Migration Evaluator, collecting on-premises server utilization telemetry to build a data-driven Total Cost of Ownership (TCO) and cloud business case.
- B. AWS Application Discovery Service, deploying agents to map network socket dependencies and group applications into sequential migration execution waves.
- C. AWS Pricing Calculator, manually entering estimated EC2 instance types, EBS storage volumes, and data transfer rates into a web-based cost spreadsheet.
- D. AWS Cost Explorer, analyzing historical AWS billing data, Savings Plans coverage, and monthly usage trends across linked member accounts.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** A
>
> **Por qué es correcta:**
> AWS Migration Evaluator (anteriormente TSO Logic) es el servicio de evaluación económica de AWS diseñado para crear casos de negocio basados en datos. Recolecta la utilización real de recursos on-premises (modelando CPU y RAM aprovisionadas vs consumidas) y genera reportes de TCO comparativos que optimizan el tallaje de instancias y las licencias de Microsoft (BYOL).
>
> **Por qué fallan las demás opciones:**
> - **Opción B:** Application Discovery Service se enfoca en el inventario técnico y mapeo de dependencias de red de servidores para planificar la migración, no en generar casos de negocio ejecutivos de TCO.
> - **Opción C:** AWS Pricing Calculator es una calculadora manual para estimar costos de arquitecturas que el usuario configura a mano; no analiza el uso histórico de servidores on-premises automáticamente.
> - **Opción D:** AWS Cost Explorer analiza el gasto histórico de recursos que ya están corriendo dentro de cuentas de AWS; no analiza servidores on-premises.
>
> **Trampa de examen:**
> Para construir el caso de negocio de migración y análisis de TCO basado en uso real de servidores on-premises: usa AWS Migration Evaluator.

---

## Pregunta 38 de 50: Migración homogénea de base de datos Oracle a Amazon RDS for Oracle

*Dominio 4 · Tarea: 4.2 — Determinar el enfoque de migración óptimo*

### Enunciado

An enterprise operates a mission-critical 8 TB Oracle Enterprise Edition database on-premises. The company decides to migrate the database to Amazon RDS for Oracle under the Bring Your Own License (BYOL) model. The database transaction volume is high, and the maintenance window for final cutover is only 10 minutes. The on-premises database version is identical to the target Amazon RDS version. What is the MOST reliable and efficient migration strategy?

### Opciones de respuesta

- A. Export the entire 8 TB Oracle database using Oracle Data Pump (expdp) into dump files, upload the files to Amazon S3, and import them into Amazon RDS for Oracle using impdp.
- B. Create a cold physical backup of the 8 TB Oracle database onto archival magnetic tapes, ship the tapes securely to an AWS facility, and restore the database into Amazon RDS.
- C. Use Oracle Data Guard to configure Amazon RDS for Oracle as a physical standby replica over AWS Direct Connect, keep it synchronized, and perform a switchover during the 10-minute cutover.
- D. Use AWS Database Migration Service (AWS DMS) configured with a full-load-only migration task over AWS Direct Connect without enabling ongoing Change Data Capture (CDC).


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** C
>
> **Por qué es correcta:**
> Para bases de datos Oracle homogéneas Enterprise Edition, usar las herramientas nativas de Oracle como Data Guard es el método estándar de la industria. Permite que la instancia RDS opere como una réplica física en espera sincronizada continuamente por Direct Connect; la conmutación por error (switchover) es instantánea y garantiza cero pérdida de datos dentro del límite de 10 minutos.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Data Pump para una base de 8 TB tarda horas en exportar e importar, y los cambios que ocurran durante la transferencia se pierden sin un mecanismo de replicación activa.
> - **Opción B:** Los envíos físicos de cintas son lentos y no ofrecen sincronización continua de deltas para cumplir una ventana de 10 minutos.
> - **Opción D:** Un DMS Full Load sin CDC deja una brecha masiva de datos y obliga a detener la base durante horas para evitar inconsistencias.
>
> **Trampa de examen:**
> Migración homogénea de Oracle Enterprise a RDS for Oracle con mínimo tiempo de corte: la mejor práctica técnica es Oracle Data Guard (o Oracle GoldenGate).

---

## Pregunta 39 de 50: Modernización de almacenamiento compartido Windows con Amazon FSx

*Dominio 4 · Tarea: 4.3 — Determinar una nueva arquitectura cloud para cargas existentes*

### Enunciado

A corporate environment has multiple legacy Windows applications running on Amazon EC2 instances across two Availability Zones. The applications require concurrent read/write access to a shared file system via the SMB protocol. The file system must support Microsoft Active Directory domain integration, Windows NTFS permissions, DFS Namespaces, and automated daily backups, with automatic sub-minute failover if an Availability Zone fails. Which storage solution should be deployed?

### Opciones de respuesta

- A. Deploy an Amazon Elastic File System (EFS) file system configured with Max I/O performance mode and mount it via NFS across all Windows EC2 instances.
- B. Configure an Amazon S3 bucket mounted directly onto the Windows EC2 instances using an AWS Storage Gateway File Gateway appliance with an SMB share.
- C. Deploy Amazon FSx for Windows File Server in a Multi-AZ configuration joined to the corporate AWS Managed Microsoft AD domain for native SMB and NTFS ACL support.
- D. Provision an Amazon EBS General Purpose SSD (gp3) volume configured with EBS Multi-Attach enabled and attach it simultaneously across all Windows EC2 instances.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** C
>
> **Por qué es correcta:**
> Amazon FSx for Windows File Server es un servicio totalmente administrado construido nativamente sobre Windows Server. Proporciona soporte completo para el protocolo SMB, integración directa con Active Directory, permisos NTFS y DFS Namespaces. La opción Multi-AZ replica datos de forma sincrónica y realiza failover automático en menos de 1 minuto ante la pérdida de una AZ.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Amazon EFS es un sistema de archivos nativo de Linux que opera sobre el protocolo NFS; no soporta de forma nativa SMB ni permisos NTFS de Windows.
> - **Opción B:** Montar S3 a través de Storage Gateway introduce latencia, no soporta semántica de bloqueo de archivos SMB estándar y carece de conmutación automática de clúster activo-pasivo.
> - **Opción D:** EBS Multi-Attach solo funciona en la misma Zona de Disponibilidad; no puede adjuntarse a través de múltiples AZs y no implementa un sistema de archivos SMB compartido.
>
> **Trampa de examen:**
> Almacenamiento de archivos compartido para aplicaciones Windows que requieran SMB, Active Directory y NTFS con alta disponibilidad Multi-AZ: la respuesta siempre es Amazon FSx for Windows File Server Multi-AZ.

---

## Pregunta 40 de 50: Migración de mainframe legacy con AWS Mainframe Modernization

*Dominio 4 · Tarea: 4.3 — Determinar una nueva arquitectura cloud para cargas existentes*

### Enunciado

An insurance enterprise runs core transaction workloads on an on-premises IBM z/OS mainframe. The mainframe runs legacy COBOL programs and DB2 data stores. The enterprise needs to migrate these workloads to AWS to reduce annual multi-million dollar MIPS licensing fees. The enterprise wants to automatically convert the COBOL codebase into modern Java microservices while migrating the DB2 relational data to Amazon Aurora PostgreSQL with automated testing. Which AWS service is designed specifically for this purpose?

### Opciones de respuesta

- A. AWS Application Migration Service (AWS MGN) to perform continuous block-level lift-and-shift replication of the IBM z/OS mainframe operating system onto Amazon EC2 instances.
- B. AWS Mainframe Modernization with the Automated Refactor pattern (AWS Blu Age) to transform legacy COBOL programs and DB2 databases into modern Java microservices.
- C. AWS Serverless Application Model (AWS SAM) to automatically transpile mainframe JCL batch scripts and COBOL copybooks into AWS Lambda functions and API Gateway.
- D. AWS Snowmobile to physically transport the mainframe storage volumes to AWS and execute legacy z/OS binary workloads inside standard Docker containers on Amazon ECS.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** B
>
> **Por qué es correcta:**
> AWS Mainframe Modernization es el servicio administrado creado específicamente para migrar y modernizar cargas de mainframe. Ofrece dos patrones: Replatform (emulación en Micro Focus) y Automated Refactor (con AWS Blu Age), el cual traduce automáticamente el código COBOL heredado a aplicaciones modernas Java orientadas a servicios sobre Aurora PostgreSQL.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** AWS MGN es para servidores x86 virtuales o físicos; no puede replicar la arquitectura de hardware ni sistemas operativos propietarios de Mainframes IBM z/OS.
> - **Opción C:** AWS SAM es un framework para definir aplicaciones serverless en CloudFormation; no realiza conversión de código COBOL ni migración de mainframes.
> - **Opción D:** AWS Snowmobile es un contenedor físico para transferencias masivas de datos a escala de exabytes, no una herramienta de transformación de software.
>
> **Trampa de examen:**
> Para modernizar código COBOL de mainframe y migrar a microservicios Java en AWS: usa AWS Mainframe Modernization con el patrón Automated Refactor (AWS Blu Age).

---


# Bloque 5: Dominio 5

## Pregunta 41 de 50: Pipeline CI/CD multicuenta y multirregión con cifrado KMS personalizado

*Dominio 5 · Tarea: 5.2 — Diseñar pipelines de CI/CD y DevSecOps*

### Enunciado

An enterprise operates a shared Tools AWS account and separate Production accounts across us-east-1 and us-west-2. The DevOps team builds a continuous deployment pipeline using AWS CodePipeline in the Tools account. The pipeline must build Docker images, test them, and deploy them to Amazon ECS clusters running in both Production accounts in both Regions. The S3 artifact bucket must be secured so that member accounts can read build artifacts. Which combination of actions allows the cross-account pipeline to deploy successfully?

### Opciones de respuesta

- A. In the Tools account, encrypt the S3 artifact bucket using the default aws/s3 AWS managed key. In each Production account, attach an IAM policy to the ECS task execution role granting s3:GetObject access to the Tools bucket.
- B. In the Tools account, encrypt the S3 artifact bucket with a KMS CMK granting cross-account access to Production deployment roles. Create cross-account roles in Production trusting CodePipeline, and configure cross-account/cross-Region stages.
- C. Configure the S3 artifact bucket policy in the Tools account with public read access restricted by an aws:SourceIp condition matching AWS regional CIDR ranges, and configure CodePipeline to fetch artifacts over HTTPS URLs.
- D. Deploy separate AWS CodePipeline instances inside each Production account and establish an inter-region VPC peering connection back to the Tools account so CodeBuild can pull source code directly from CodeCommit.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** B
>
> **Por qué es correcta:**
> Para pipelines multicuenta en AWS CodePipeline, el bucket de artefactos de S3 DEBE estar cifrado con una clave KMS Customer Managed Key (CMK), ya que la clave predeterminada aws/s3 no admite políticas de clave entre cuentas. La política de la clave CMK y la política del bucket S3 deben autorizar a los roles de despliegue de las cuentas de producción, los cuales asume CodePipeline para ejecutar acciones en otras cuentas y regiones.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** La clave administrada por defecto aws/s3 no puede ser compartida entre diferentes cuentas de AWS; cualquier intento de descarga cross-account fallará por acceso denegado en KMS.
> - **Opción C:** Hacer un bucket de artefactos públicamente accesible viola los estándares básicos de seguridad corporativa y expone propiedad intelectual.
> - **Opción D:** Duplicar pipelines en cada cuenta de producción fragmenta el gobierno del CI/CD y contradice el modelo estándar de cuenta central de Tools.
>
> **Trampa de examen:**
> En CodePipeline multicuenta: el bucket de S3 de artefactos NUNCA puede usar la clave por defecto aws/s3. Obligatoriamente requiere una clave KMS CMK con permisos concedidos a las cuentas destino.

---

## Pregunta 42 de 50: Integración de análisis de vulnerabilidades en contenedores en el pipeline de CI/CD

*Dominio 5 · Tarea: 5.3 — Implementar controles de seguridad y gobernanza en pipelines*

### Enunciado

A financial company builds and deploys microservices packaged as Docker containers on Amazon EKS. The DevSecOps policy mandates that container images must be scanned for operating system and application package vulnerabilities prior to deployment. If any CRITICAL or HIGH Common Vulnerabilities and Exposures (CVEs) are detected, the deployment pipeline must automatically halt, preventing the image from reaching production. What is the MOST automated solution to enforce this gate?

### Opciones de respuesta

- A. In the application Dockerfile, add a curl command to download an open-source CVE vulnerability list during docker build and evaluate installed packages, failing the build if a non-zero exit code is returned.
- B. Configure an Amazon EC2 cron job that runs weekly to pull all container images from Amazon ECR, scan them locally using a custom Python script, and email vulnerability summaries to the DevSecOps team.
- C. Deploy a third-party host antivirus agent on every Amazon EKS worker node to monitor container filesystems and inspect running container layers for known vulnerabilities after pods are scheduled in production.
- D. Enable Amazon ECR enhanced scanning with Amazon Inspector. In CodePipeline, add a CodeBuild step after pushing the image that polls DescribeImageScanFindings and fails the pipeline if findings exceed the severity threshold.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** D
>
> **Por qué es correcta:**
> Amazon ECR Enhanced Scanning utiliza Amazon Inspector para escanear automáticamente imágenes de contenedores en busca de vulnerabilidades tanto a nivel de paquetes de SO como de dependencias de lenguaje de programación. Al integrar un paso de validación en CodeBuild dentro del pipeline, se evalúan los resultados del escaneo y se bloquea el paso de despliegue proactivamente antes de que la imagen sea promovida a producción.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Descargar listas con curl en el Dockerfile es frágil, carece de base de datos actualizada de CVEs y no valida dependencias compiladas de forma exhaustiva.
> - **Opción B:** Un escaneo semanal a posteriori detecta problemas días después de que la imagen vulnerable ya fue desplegada en producción, incumpliendo el control preventivo en el pipeline.
> - **Opción C:** Escanear contenedores después de que ya están en ejecución en el clúster viola el principio DevSecOps de validación previa (shift-left security).
>
> **Trampa de examen:**
> Para escanear contenedores en ECR contra CVEs de SO y dependencias de código: habilita Enhanced Scanning con Amazon Inspector y valida los findings en el pipeline de CI/CD para frenar el despliegue.

---

## Pregunta 43 de 50: Pipeline automatizado de Golden AMIs con distribución multicuenta

*Dominio 5 · Tarea: 5.1 — Diseñar pipelines de pruebas y artefactos automatizados*

### Enunciado

An organization operating across 60 AWS accounts requires hardened 'Golden AMIs' for all Amazon EC2 workloads. The security team updates base AMIs monthly with security patches, antivirus agents, and compliance configuration scripts. The process must automatically build the AMI, run automated validation tests, and distribute the approved AMI to all 60 accounts and multiple Regions, while deregistering outdated AMIs. Which solution achieves this with the LEAST operational overhead?

### Opciones de respuesta

- A. Use EC2 Image Builder with build and test components, and configure distribution settings targeting all 60 account IDs and Regions on a monthly schedule, using EventBridge to notify teams of new AMIs.
- B. Maintain a custom HashiCorp Packer template on a central EC2 instance to build hardened AMIs, and execute a Python script that iterates through all 60 accounts calling ModifyImageAttribute to share each AMI.
- C. Use AWS Systems Manager State Manager to continuously execute OS patching commands on all running production EC2 instances across 60 accounts and take automated EBS snapshots every Sunday night.
- D. Create an AWS CloudFormation template deployed via StackSets that launches a temporary EC2 instance in each of the 60 accounts, runs user data patching scripts, and invokes Lambda to create local AMIs.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** A
>
> **Por qué es correcta:**
> EC2 Image Builder es el servicio completamente administrado de AWS para automatizar la creación, prueba y distribución de imágenes de máquinas virtuales. Las 'Distribution Settings' admiten compartir y replicar AMIs automáticamente a múltiples cuentas de AWS Organizations y regiones sin scripts personalizados, incluyendo la eliminación y ciclo de vida de versiones anteriores.
>
> **Por qué fallan las demás opciones:**
> - **Opción B:** Gestionar Packer e invocar scripts caseros de Python para compartir y copiar AMIs en 60 cuentas y múltiples regiones requiere mantenimiento continuo de infraestructura y credenciales.
> - **Opción C:** Parchear instancias de producción activas y tomar snapshots no produce una 'Golden AMI' inmutable estandarizada y expone los entornos a desincronizaciones.
> - **Opción D:** Desplegar instancias temporales por CloudFormation en 60 cuentas por separado multiplica los costos y la sobrecarga operativa innecesariamente.
>
> **Trampa de examen:**
> Para construir, probar, endurecer y distribuir Golden AMIs automáticamente entre cuentas y regiones: la solución nativa es EC2 Image Builder.

---

## Pregunta 44 de 50: Auto-reparación automatizada y respuesta a incidentes en flotas de EC2

*Dominio 5 · Tarea: 5.4 — Diseñar automatización de operaciones y sistemas resilientes*

### Enunciado

An enterprise runs an e-commerce catalog application on EC2 instances in an Auto Scaling group. Occasionally, application processes crash or freeze due to memory leaks, leaving instances passing basic EC2 system status checks but failing application health checks. The operations team requires an automated solution that detects application failure, collects diagnostic heap memory dumps from the failing instance into an Amazon S3 bucket for developer analysis, and terminates the unhealthy instance so Auto Scaling replaces it with a healthy one. Which solution fulfills these requirements?

### Opciones de respuesta

- A. Configure the Auto Scaling group health check type to EC2 only so the hypervisor monitors hardware state, and instruct developers to connect manually via SSH to capture memory dumps when alerts fire.
- B. Deploy a local cron script inside every EC2 instance that probes the application HTTP port every minute and immediately executes shutdown -h now on the operating system if the local port stops responding.
- C. Configure the Auto Scaling group to use ELB health checks, and use EventBridge to capture Terminate Lifecycle Hook events and trigger SSM Automation Run Command to upload heap dumps to S3 before termination.
- D. Increase the health check grace period on the Auto Scaling group to 3,600 seconds and suspend the Terminate and HealthCheck scaling processes so unhealthy instances remain running for manual inspection.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** C
>
> **Por qué es correcta:**
> Usar 'ELB health checks' en el Auto Scaling Group permite detectar fallos a nivel de aplicación (no solo fallos de hardware del hypervisor). Configurar un Lifecycle Hook para el evento de terminación pausa la eliminación de la instancia, permitiendo que EventBridge dispare un documento de Systems Manager para recopilar diagnósticos (memory dumps) y subirlos a S3 antes de permitir que el ASG destruya y reemplace la instancia.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** El chequeo de tipo EC2 solo detecta caídas de hardware o del kernel; no detecta cuelgues o bloqueos a nivel de aplicación HTTP/S.
> - **Opción B:** Un cron job local en una máquina con la memoria congelada o bloqueada suele fallar y no garantiza la entrega confiable de dumps de memoria.
> - **Opción D:** Aumentar el grace period a 1 hora deja instancias no funcionales atendiendo tráfico de usuarios durante 60 minutos, degradando la experiencia del cliente.
>
> **Trampa de examen:**
> Para recolectar diagnósticos, volcados de memoria o registros forenses antes de que un Auto Scaling group destruya una instancia fallida: usa Auto Scaling Lifecycle Hooks + Systems Manager Run Command.

---

## Pregunta 45 de 50: Despliegues progresivos y seguros en arquitecturas serverless con AWS SAM y CodeDeploy

*Dominio 5 · Tarea: 5.2 — Diseñar pipelines de CI/CD y DevSecOps*

### Enunciado

A financial startup deploys payment processing microservices using AWS Lambda and Amazon API Gateway defined with the AWS Serverless Application Model (AWS SAM). The startup must implement safe deployment practices: new Lambda function versions must be tested with 10% of production traffic for 10 minutes before shifting the remaining 90%. If any 5xx server errors or latency spikes occur during this canary period, traffic must automatically roll back to the previous version immediately. What is the MOST effective way to configure this deployment strategy?

### Opciones de respuesta

- A. Define two separate Lambda functions (V1 and V2) inside the SAM template and place them behind an Application Load Balancer with weighted target groups updated manually via a custom Python script.
- B. In the SAM template, set DeploymentPreference to Linear10PercentEvery1Minute or Canary10Percent10Minutes and reference CloudWatch Alarms under the Alarms property to trigger automated rollback via AWS CodeDeploy.
- C. In the Amazon API Gateway console, manually deploy a separate stage named Beta and ask the support team to validate test transactions against the Beta URL for 10 minutes before updating Production.
- D. Deploy a second independent Amazon API Gateway endpoint for the new version and configure an Amazon Route 53 weighted routing policy to gradually split client DNS traffic between the two domains.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** B
>
> **Por qué es correcta:**
> AWS SAM se integra de forma nativa con AWS CodeDeploy mediante la propiedad DeploymentPreference. Especificar 'Canary10Percent10Minutes' automatiza la creación de alias de Lambda y desvía el 10% del tráfico durante 10 minutos antes de completar el despliegue. Si alguna alarma de CloudWatch asociada se activa, CodeDeploy aborta la operación y conmuta el alias a la versión estable de inmediato.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Gestionar dos funciones Lambda separadas y alterar pesos manualmente con scripts no utiliza las capacidades nativas de versiones/alias de Lambda ni provee rollback automatizado integrado.
> - **Opción C:** Pruebas manuales con URLs separadas de Beta dependen de intervención humana, no evalúan tráfico real de producción y carecen de conmutación automatizada.
> - **Opción D:** Route 53 weighted routing sufre de retrasos por caché de DNS en clientes y no ofrece la granularidad ni el rollback instantáneo que provee CodeDeploy a nivel de alias de Lambda.
>
> **Trampa de examen:**
> En despliegues serverless con AWS SAM: la forma canónica de hacer Canary con rollback ante alarmas de CloudWatch es la propiedad DeploymentPreference (gestionada por CodeDeploy).

---

## Pregunta 46 de 50: Validación preventiva de políticas de seguridad en Infrastructure as Code (IaC)

*Dominio 5 · Tarea: 5.3 — Implementar controles de seguridad y gobernanza en pipelines*

### Enunciado

An enterprise development team uses AWS CloudFormation to provision cloud infrastructure across multiple accounts. The security team discovers that developers frequently commit templates that create unencrypted S3 buckets, open security groups (0.0.0.0/0 on port 22), or lack mandatory tags. The security team mandates that these policy violations must be caught in the local developer environment and in the CI/CD pipeline before any CloudFormation API calls are made to AWS. Which tool is specifically designed to write policy-as-code rules to validate CloudFormation templates against compliance policies?

### Opciones de respuesta

- A. AWS Systems Manager State Manager, applying compliance policies to running EC2 instances after CloudFormation stack creation finishes.
- B. Amazon Inspector, scanning live EC2 instances, container images, and Lambda functions for software CVEs and unintended network exposure.
- C. AWS Trusted Advisor, evaluating existing deployed account resources against best practices for cost, performance, and security checks.
- D. AWS CloudFormation Guard (cfn-guard), validating CloudFormation templates locally and in CI/CD pipelines against policy-as-code rules pre-deployment.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** D
>
> **Por qué es correcta:**
> AWS CloudFormation Guard (cfn-guard) es una herramienta de código abierto de política como código (Policy-as-Code) específica para validar plantillas de CloudFormation y Terraform contra reglas de cumplimiento personalizadas antes del despliegue (shift-left). Puede ejecutarse en local (CLI) y en pipelines de CI/CD para rechazar plantillas no conformes antes de invocar la API de CloudFormation.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** SSM State Manager aplica configuraciones sobre instancias EC2 en ejecución; no valida plantillas de CloudFormation antes de su despliegue.
> - **Opción B:** Amazon Inspector escanea instancias EC2 y repositorios ECR en busca de vulnerabilidades de software; no analiza sintaxis de plantillas de IaC.
> - **Opción C:** AWS Trusted Advisor es un servicio en la nube que emite recomendaciones sobre cuentas activas de AWS; no se ejecuta localmente ni en pipelines de código.
>
> **Trampa de examen:**
> Para validar plantillas de CloudFormation contra reglas de seguridad y etiquetas en local y en el pipeline ANTES del despliegue: la herramienta oficial de AWS es AWS CloudFormation Guard.

---

## Pregunta 47 de 50: Gobernanza de secretos centralizados con replicación multirregión y rotación automática

*Dominio 5 · Tarea: 5.4 — Diseñar automatización de operaciones y sistemas resilientes*

### Enunciado

A multi-region application deployed in us-east-1 and us-west-2 requires access to an Amazon Aurora database credentials secret. To support local low-latency access and regional disaster recovery, the secret must be synchronized across both Regions. Corporate policy mandates that the database password must be rotated every 30 days without manual intervention, and client applications in both Regions must experience zero downtime during password rotation. How should the solutions architect implement this requirement?

### Opciones de respuesta

- A. Store the secret in AWS Secrets Manager in us-east-1 with cross-Region replication to us-west-2 and automatic Lambda rotation enabled, allowing applications in both Regions to read from their local endpoint.
- B. Store the database credentials in an Amazon DynamoDB Global Table with client-side encryption, and configure an EventBridge cron rule to trigger an EC2 instance that updates the database password.
- C. Store the database credentials in AWS Systems Manager Parameter Store in us-east-1, and deploy a scheduled AWS Lambda function to copy updated parameter values across to Parameter Store in us-west-2.
- D. Save the database credentials inside a JSON configuration file stored in an encrypted Amazon S3 bucket in us-east-1 and replicate the file to us-west-2 using S3 Cross-Region Replication (CRR).


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** A
>
> **Por qué es correcta:**
> AWS Secrets Manager admite la replicación nativa de secretos entre múltiples regiones. Al configurar la rotación automática en la región primaria, Secrets Manager utiliza una función Lambda que crea una contraseña secundaria, actualiza la base de datos y conmuta el secreto sin tiempo de inactividad, replicando automáticamente la nueva versión a la región secundaria.
>
> **Por qué fallan las demás opciones:**
> - **Opción B:** DynamoDB no gestiona la lógica de rotación de credenciales en bases de datos relacionales ni maneja el ciclo de vida de secrets de forma administrada.
> - **Opción C:** SSM Parameter Store no ofrece replicación multirregión nativa integrada con rotación automática de contraseñas de bases de datos sin código custom.
> - **Opción D:** Almacenar contraseñas en archivos de configuración en S3 no proporciona rotación automática ni permite a las aplicaciones obtener credenciales dinámicas en tiempo de ejecución de forma segura.
>
> **Trampa de examen:**
> Para secretos compartidos multirregión con rotación periódica automática sin downtime: usa AWS Secrets Manager con replicación multirregión nativa.

---

## Pregunta 48 de 50: Lanzamiento progresivo de funcionalidades con AWS AppConfig Feature Flags

*Dominio 5 · Tarea: 5.2 — Diseñar pipelines de CI/CD y DevSecOps*

### Enunciado

An e-commerce company wants to release a new checkout workflow to a small percentage of users and gradually increase the exposure over several days. The operations team requires the capability to instantly toggle the feature off (kill switch) within seconds without redeploying application code or restarting application servers. Furthermore, if the new feature causes application error spikes in Amazon CloudWatch, the system must automatically revert the configuration. Which solution meets these requirements with the LEAST operational overhead?

### Opciones de respuesta

- A. Store feature flag configuration settings inside an Amazon RDS table and configure all application web servers to poll the database every second for dynamic rollout percentage updates.
- B. Create a new application build with hardcoded conditional percentage logic for each rollout stage and deploy each increment through AWS CodeDeploy using an all-at-once deployment strategy.
- C. Use AWS AppConfig to manage feature flags with a gradual deployment strategy and a CloudWatch alarm rollback monitor, retrieving updates dynamically via the AppConfig Agent or SDK.
- D. Store feature flag settings in AWS Systems Manager Parameter Store and run a custom polling daemon on each EC2 instance that restarts the web server process whenever a parameter version changes.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** C
>
> **Por qué es correcta:**
> AWS AppConfig (capacidad de AWS Systems Manager) está diseñado específicamente para feature flags y configuraciones dinámicas de aplicaciones en tiempo de ejecución. Permite despliegues controlados progresivos, validación mediante esquemas, rollback automático instantáneo ante alarmas de CloudWatch y revocación de emergencia (kill switch) en segundos sin reiniciar servidores.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** Consultar una base de datos relacional cada segundo desde cientos de servidores genera una sobrecarga innecesaria en la base de datos y carece de estrategias de despliegue progresivo controladas.
> - **Opción B:** Recompilar y redesplegar código para cada ajuste porcentual es lento, propenso a errores y completamente ineficiente como kill switch.
> - **Opción D:** Reiniciar los servidores web interrumpe las conexiones activas de los usuarios y añade degradación del servicio en lugar de actualizar la configuración en caliente.
>
> **Trampa de examen:**
> Para Feature Flags, despliegues progresivos de configuración y kill-switch en segundos con rollback automático sin reiniciar servidores: usa AWS AppConfig.

---

## Pregunta 49 de 50: Remediación automática e inmediata de credenciales IAM filtradas

*Dominio 5 · Tarea: 5.3 — Implementar controles de seguridad y gobernanza en pipelines*

### Enunciado

A security incident response team discovers that long-term IAM user access keys are occasionally committed accidentally to public GitHub repositories by contractors. The company needs an automated solution that detects leaked AWS access keys immediately, invalidates the compromised access keys within seconds of public exposure, and notifies the security operations center. Which architecture provides the FASTEST and most automated response?

### Opciones de respuesta

- A. Configure an EventBridge rule listening for AWS Health AWS_RISK_CREDENTIALS_EXPOSED events, targeting a Lambda function that calls UpdateAccessKey to deactivate the key and sends an SNS alert.
- B. Configure an AWS Config rule running every 24 hours to detect IAM users with access keys older than 90 days and trigger an AWS Systems Manager Automation runbook to delete expired keys.
- C. Deploy Amazon Inspector agents across all developer workstations and laptops to scan local Git repositories every 24 hours for accidentally committed AWS IAM access key strings.
- D. Configure an account-wide AWS IAM password policy requiring all IAM users to manually rotate their console passwords and programmatic access keys every 24 hours via the IAM console.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** A
>
> **Por qué es correcta:**
> AWS monitoriza repositorios públicos de código y, al detectar credenciales de AWS expuestas, emite de inmediato un evento en AWS Health bajo el código 'AWS_RISK_CREDENTIALS_EXPOSED'. Capturar este evento mediante Amazon EventBridge permite disparar una función Lambda en segundos para desactivar (`Status: Inactive`) la clave comprometida y alertar al equipo de seguridad por SNS.
>
> **Por qué fallan las demás opciones:**
> - **Opción B:** Las comprobaciones diarias de AWS Config detectan antigüedad de claves, no filtraciones en tiempo real; esperar horas o un día deja las credenciales expuestas a explotación masiva.
> - **Opción C:** Amazon Inspector no es un agente de endpoint para laptops de usuarios; opera en EC2 y ECR en la nube.
> - **Opción D:** Forzar rotación diaria de claves IAM no previene que una clave válida filtrada sea utilizada por atacantes minutos después de ser expuesta.
>
> **Trampa de examen:**
> Para neutralizar credenciales de AWS expuestas públicamente en GitHub u otras plataformas en segundos: captura el evento de AWS Health 'AWS_RISK_CREDENTIALS_EXPOSED' con EventBridge y desactiva la clave con Lambda.

---

## Pregunta 50 de 50: Simulación de fallos e ingeniería de caos con AWS Fault Injection Simulator (FIS)

*Dominio 5 · Tarea: 5.4 — Diseñar automatización de operaciones y sistemas resilientes*

### Enunciado

A financial banking platform operates an active-active multi-region workload across us-east-1 and us-west-2 using Amazon DynamoDB Global Tables and Route 53 ARC routing controls. To validate business continuity readiness before an annual compliance audit, the reliability engineering team must run controlled chaos engineering experiments in production. The experiment must simulate a severe regional outage by draining network traffic from us-east-1, stressing CPU on backend EC2 instances, and verifying that automated failover occurs without human intervention. The experiment must automatically stop if critical application error rates exceed safety thresholds. Which service should be used to orchestrate this experiment?

### Opciones de respuesta

- A. AWS CloudFormation StackSets, automating consistent deployment of infrastructure templates across multiple AWS accounts and Regions.
- B. AWS Systems Manager Patch Manager, automating the scheduled installation of operating system and application security patches across fleets.
- C. Amazon CloudWatch Synthetics, running configurable canary scripts to continuously monitor production REST API endpoints and web latency.
- D. AWS Fault Injection Simulator (AWS FIS), running controlled chaos experiments with CloudWatch alarm stop conditions to validate resilience.


> [!question]- Ver respuesta y justificación
> **Respuesta correcta:** D
>
> **Por qué es correcta:**
> AWS Fault Injection Simulator (AWS FIS) es el servicio administrado de ingeniería de caos de AWS. Permite diseñar y ejecutar experimentos controlados sobre recursos reales (inyectar latencia de red, drenar tráfico en AZs o regiones, simular estrés de CPU y desconexiones de bases de datos). Incluye de forma nativa 'Stop Conditions' que abortan el experimento inmediatamente si las alarmas de CloudWatch superan umbrales de seguridad críticos.
>
> **Por qué fallan las demás opciones:**
> - **Opción A:** CloudFormation StackSets gestiona despliegues de plantillas de infraestructura; no inyecta fallos de estrés ni gestiona condiciones de parada de caos.
> - **Opción B:** SSM Patch Manager instala parches del sistema operativo; no simula caídas regionales ni estrés de CPU.
> - **Opción C:** CloudWatch Synthetics monitoriza endpoints enviando peticiones periódicas; es una herramienta de observación de telemetría, no un generador de inyección de fallos controlado.
>
> **Trampa de examen:**
> Para realizar pruebas de caos controladas, simulación de fallos en producción y validación de resiliencia con stop conditions de seguridad: la herramienta oficial de AWS es AWS Fault Injection Simulator (AWS FIS).

---

