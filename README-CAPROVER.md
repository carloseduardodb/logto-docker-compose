# Deploy Logto no CapRover

## Como fazer deploy

1. **Crie uma nova app no CapRover:**
   - Nome: `logto` (ou outro nome)
   - Marque "Has Persistent Data"

2. **Faça o deploy:**
   - Vá em "Deployment" 
   - Upload o arquivo `docker-compose-caprover.yml`
   - Ou use Git/GitHub

3. **Configure domínios:**
   - App principal: `logto.seudominio.com`
   - Admin: Crie nova app `logto-admin` apontando para porta 3002

## Arquivos necessários

- ✅ `docker-compose-caprover.yml` (adaptado para CapRover)
- ✅ `captain-definition` (configuração do deploy)

## Diferenças do CapRover

- ✅ **Variáveis $$cap_appname** automáticas
- ✅ **Rede gerenciada** pelo CapRover  
- ✅ **Domínios automáticos**
- ✅ **SSL automático**
- ✅ **Volumes persistentes**

## URLs finais

- **App:** https://logto.seudominio.com
- **Admin:** https://logto-admin.seudominio.com