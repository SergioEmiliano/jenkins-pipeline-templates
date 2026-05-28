# jenkins-pipeline-templates

Templates reutilizáveis de pipelines declarativos para Jenkins. Prontos para uso em projetos Java/Spring Boot com Docker.

## Pipelines Disponíveis

### `java-maven.Jenkinsfile`
Pipeline completo de build e teste para projetos Maven.
- Checkout → Compile → Test → Package
- Publica relatórios JUnit
- Arquiva o JAR gerado

**Quando usar:** projetos Java com Maven que precisam de CI básico.

---

### `docker-build-push.Jenkinsfile`
Build da imagem Docker e push para Docker Hub.
- Autentica via Jenkins Credentials
- Tag versionada (`build number`) + `latest`
- Limpeza local da imagem após push

**Pré-requisitos:** Credencial `dockerhub-credentials` configurada no Jenkins.

---

### `full-deploy.Jenkinsfile`
Pipeline completo: test → build → push → deploy (staging ou production).
- Parâmetro de ambiente via interface Jenkins
- Gate de aprovação manual para produção
- Deploy via SSH com substituição zero-downtime simples

**Pré-requisitos:** Credenciais SSH configuradas (`staging-server-key`, `production-server-key`).

---

## Como usar

1. No Jenkins, crie um item do tipo **Pipeline**
2. Em *Pipeline definition*, selecione **Pipeline script from SCM**
3. Aponte para este repositório
4. Em *Script Path*, informe o caminho do Jenkinsfile desejado (ex: `pipelines/java-maven.Jenkinsfile`)

## Estrutura

```
pipelines/
├── java-maven.Jenkinsfile        # CI: build e teste Maven
├── docker-build-push.Jenkinsfile # CD: build e push de imagem Docker
└── full-deploy.Jenkinsfile       # CI/CD completo com deploy SSH
```
