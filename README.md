# Governança e Conformidade no Azure (AZ-900)

## 1. Introdução  
Governança e conformidade no Azure garantem que os recursos em nuvem sejam **criados, gerenciados e protegidos de acordo com padrões internos e regulamentações externas** (LGPD, GDPR, ISO, HIPAA, SOC).  

Essas ferramentas ajudam a:  
- Prevenir **erros humanos** como exclusões acidentais.  
- Garantir **conformidade regulatória**.  
- Padronizar ambientes de nuvem.  
- Organizar custos e responsabilidades.  
- Proteger informações sensíveis.  

---

## 2. Azure Policy  

### O que é  
O **Azure Policy** é o serviço que permite **criar, aplicar e monitorar regras** de conformidade em assinaturas, grupos de recursos ou recursos individuais.  

### Para que serve  
- Garantir que recursos atendam a padrões definidos.  
- Detectar recursos em desconformidade (**non-compliant**).  
- Aplicar correções automáticas (**remediation**).  

### Estados de conformidade  
- **Compliant:** recurso dentro da regra.  
- **Non-Compliant:** recurso fora da regra.  
- **Remediation:** correção automática para trazer o recurso à conformidade.  

### Exemplos práticos  
- Restringir criação de VMs a uma região específica (ex.: Brasil).  
- Exigir **tags obrigatórias** como `Departamento` ou `Projeto`.  
- Garantir criptografia em todos os discos de VMs.  

---

## 3. Azure Blueprints  

### O que é  
O **Azure Blueprints** permite **criar pacotes padronizados de governança**, agrupando:  
- Políticas (Azure Policy).  
- RBAC (Role-Based Access Control).  
- Resource Groups.  
- Templates ARM.  

### Para que serve  
- Automatizar a criação de ambientes com **padrões de segurança e governança aplicados desde o início**.  
- Padronizar ambientes de **desenvolvimento, homologação e produção**.  

### Exemplo prático  
Um blueprint de **produção** pode incluir:  
- Rede virtual com regras de segurança (NSGs).  
- Policies exigindo criptografia em discos.  
- Papéis RBAC pré-definidos (administradores, desenvolvedores).  

---

## 4. Resource Locks (Bloqueios de Recursos)  

### O que é  
Os **Resource Locks** protegem recursos contra alterações ou exclusões acidentais.  
Eles podem ser aplicados em:  
- Recursos individuais.  
- Grupos de Recursos.  
- Assinaturas inteiras.  

### Tipos de bloqueio  
- **Delete (Não excluir):**  
  - Permite leitura e atualização.  
  - Bloqueia exclusão.  

- **ReadOnly (Somente leitura):**  
  - Permite apenas leitura.  
  - Bloqueia alterações e exclusão.  

### Comparativo  

| Tipo de Bloqueio | Leitura | Atualização | Exclusão | Movimentação de recurso |
|------------------|---------|-------------|----------|--------------------------|
| **Delete**       | ✔️      | ✔️          | ❌       | ✔️ (pode mover)          |
| **ReadOnly**     | ✔️      | ❌          | ❌       | ❌ (não pode mover)      |

---

### Bloqueio aplicado em Resource Groups  

- Se um **lock é aplicado no Resource Group**, todos os recursos dentro dele **herdam a proteção**.  
- Isso significa que:  
  - Não é possível excluir recursos dentro desse grupo.  
  - Não é possível modificar recursos (se o lock for *ReadOnly*).  
- **Importante:** se o recurso for **movido para outro Resource Group sem lock**, a proteção **não acompanha o recurso**.  
  - Após a movimentação, o recurso pode ser excluído normalmente (desde que o usuário tenha permissão).  

**Exemplo prático:**  
- Grupo `ProdRG` possui um **Delete lock**.  
- Nenhum recurso dentro dele pode ser excluído.  
- Se uma VM `VM1` for movida para o grupo `DevRG` (sem lock), ela poderá ser excluída.  

---

## 5. Service Trust Portal (Portal de Confiança do Serviço)  

### O que é  
O **Service Trust Portal (STP)** é a plataforma da Microsoft que fornece informações sobre **segurança, conformidade e privacidade** dos serviços em nuvem (Azure, Microsoft 365, Dynamics 365).  

### Para que serve  
- Fornecer **transparência** sobre práticas de segurança da Microsoft.  
- Disponibilizar **relatórios de auditorias independentes** (ISO 27001, SOC, NIST, GDPR, LGPD, HIPAA).  
- Apoiar empresas em **auditorias internas e externas**.  
- Acessar ferramentas como o **Compliance Manager**, para avaliar riscos de conformidade.  

### Exemplos práticos  
- Baixar relatórios de **ISO 27001** para apresentar em auditorias de segurança.  
- Consultar relatórios de conformidade com a **LGPD** para comprovar proteção de dados de clientes.  

---

## 6. Microsoft Purview  

### O que é  
O **Microsoft Purview** é a solução de **governança unificada de dados** da Microsoft.  

### Para que serve  
- Mapear e **classificar dados sensíveis** (ex.: CPF, RG, números de cartão de crédito).  
- Proteger informações com **criptografia, mascaramento e restrição de acesso**.  
- Atender normas regulatórias como **LGPD, GDPR e HIPAA**.  
- Criar um **catálogo de dados (Data Catalog)** para consulta organizada.  
- Rastrear o ciclo de vida dos dados (**Data Lineage**).  

### Exemplos práticos  
- Detectar automaticamente informações pessoais em um banco de dados e aplicar criptografia.  
- Permitir que equipes de BI consultem datasets já existentes no **Data Catalog**.  

---

## 7. Diferenças entre as Ferramentas  

| Ferramenta             | O que é                                | Para que serve                                  | Exemplo prático |
|-------------------------|----------------------------------------|------------------------------------------------|-----------------|
| **Azure Policy**        | Serviço de regras                      | Garantir conformidade automática               | Exigir tags obrigatórias em recursos |
| **Blueprints**          | Pacote de governança                   | Padronizar ambientes completos                 | Implantar ambiente de produção com regras aplicadas |
| **Resource Locks**      | Bloqueio de alteração/exclusão         | Proteger recursos contra falhas humanas        | Impedir exclusão de banco crítico |
| **Service Trust Portal**| Portal de transparência e auditorias   | Acessar relatórios e certificações             | Baixar relatório ISO 27001 para auditoria |
| **Microsoft Purview**   | Governança e classificação de dados    | Identificar e proteger dados sensíveis         | Detectar CPF e aplicar criptografia |

---

## 8. Conclusão  

Na prova **AZ-900**, você precisa saber:  
- **Azure Policy:** cria e aplica regras de conformidade.  
- **Blueprints:** pacotes de governança para padronizar ambientes.  
- **Resource Locks:** impedem exclusão/alterações; se aplicados em um Resource Group, não acompanham o recurso quando movido.  
- **Service Trust Portal:** portal para acessar relatórios de auditorias, certificações e conformidade.  
- **Microsoft Purview:** governança de dados sensíveis, compliance com LGPD, GDPR, HIPAA.  

👉 **Resumo rápido para diferenciar:**  
- **Policy = regras de conformidade.**  
- **Blueprint = pacote de regras + acesso + templates.**  
- **Locks = proteção contra exclusão/alterações.**  
- **STP = portal de relatórios e certificações.**  
- **Purview = governança de dados e conformidade regulatória.**  
