# Logto Produção

## Deploy Simples

1. **Edite as URLs no docker-compose-production.yml:**
```yaml
- ENDPOINT=https://auth.seudominio.com
- ADMIN_ENDPOINT=https://admin.seudominio.com
```

2. **Execute:**
```bash
docker-compose -f docker-compose-production.yml up -d
```

## Pronto para Produção

✅ **Senha segura** definida  
✅ **Rede isolada**  
✅ **Limites de recursos**  
✅ **Volumes persistentes**  
✅ **Healthchecks**  
✅ **Sem arquivos .env**

## Configuração

- **Banco:** PostgreSQL 15 com senha `logto_prod_2024`
- **Memória:** Limite 512MB, reserva 256MB  
- **Rede:** Isolada `logto-network`
- **Volumes:** Persistentes nomeados