# RELATÓRIO DE IMPLEMENTAÇÃO DE MEDIDAS DE SEGURANÇA

**Data:** 17/02/2026  
**Empresa:** Michelsen Industries  
**Responsável:** Juliana Michelsen

---

## 1. Introdução

Este relatório apresenta a proposta de implementação de novas medidas de segurança na infraestrutura em nuvem da empresa Michelsen Industries. O objetivo do projeto é fortalecer a proteção de dados corporativos, mitigar riscos cibernéticos e garantir conformidade com boas práticas de governança em ambientes Cloud.

A estratégia foi baseada na adoção de serviços especializados da AWS voltados para monitoramento, proteção contra ameaças e controle de acesso a dados sensíveis.

---

## 2. Objetivo do Projeto

Implementar três novas medidas de segurança na infraestrutura da AWS com foco em:

- Monitoramento contínuo de ameaças  
- Proteção de dados sensíveis  
- Detecção automatizada de atividades suspeitas  

---

## 3. Descrição das Medidas Implementadas

### 🔐 Medida 1 – Monitoramento de Ameaças com Amazon GuardDuty

Foi implementado o serviço Amazon GuardDuty, responsável pela detecção inteligente de ameaças.

**Funcionalidades aplicadas:**

- Monitoramento contínuo de logs da AWS  
- Identificação de atividades maliciosas  
- Detecção de acessos não autorizados  
- Alertas automáticos para a equipe de segurança  

**Benefícios:**

- Resposta rápida a incidentes  
- Redução de riscos de invasões  
- Monitoramento automatizado sem necessidade de infraestrutura adicional  

---

### 🛡️ Medida 2 – Proteção de Dados Sensíveis com Amazon Macie

Foi adotado o serviço Amazon Macie para identificar e proteger informações sensíveis armazenadas na nuvem.

**Funcionalidades aplicadas:**

- Identificação automática de dados sensíveis (CPF, dados financeiros, etc.)  
- Classificação de informações armazenadas no Amazon S3  
- Geração de relatórios de conformidade  

**Benefícios:**

- Prevenção contra vazamento de dados  
- Adequação à LGPD  
- Visibilidade sobre dados críticos armazenados  

---

### 📊 Medida 3 – Auditoria e Conformidade com AWS CloudTrail

Foi implementado o serviço AWS CloudTrail para auditoria e rastreamento de atividades na conta AWS.

**Funcionalidades aplicadas:**

- Registro detalhado de todas as ações realizadas na conta  
- Armazenamento seguro de logs  
- Suporte para auditorias internas e externas  

**Benefícios:**

- Transparência nas operações  
- Facilidade na investigação de incidentes  
- Conformidade com normas de segurança da informação  

---

## 4. Resultados Esperados

Com a implementação das medidas descritas, espera-se:

- Aumento significativo na segurança da infraestrutura  
- Detecção proativa de ameaças  
- Maior controle sobre dados sensíveis  
- Melhoria na governança e conformidade regulatória  

---

## 5. Conclusão

A adoção dos serviços AWS voltados para segurança fortalece a postura defensiva da Michelsen Industries contra ameaças cibernéticas. A combinação de monitoramento contínuo, auditoria e proteção de dados cria uma arquitetura mais resiliente e alinhada às melhores práticas de segurança em nuvem.

Recomenda-se a revisão periódica das políticas de segurança e a expansão futura da estratégia para incluir automação de resposta a incidentes.

---

## 6. Assinatura

**Responsável pelo Projeto:**  
Juliana Michelsen  

