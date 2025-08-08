# 📦 Dependências Específicas do Projeto

Este arquivo documenta as dependências críticas e suas versões específicas necessárias para o funcionamento correto do projeto.

## 🔑 Dependências Críticas

### Mapas (Leaflet)
```bash
npm install leaflet@1.9.4 react-leaflet@4.2.1 @types/leaflet@1.9.12
```

**⚠️ IMPORTANTE**: Use exatamente estas versões para evitar conflitos:
- `leaflet@1.9.4` - Biblioteca principal de mapas
- `react-leaflet@4.2.1` - Integração React (v4, não v5!)
- `@types/leaflet@1.9.12` - Tipagens TypeScript

### React e Core
```bash
npm install react@^18.0.0 react-dom@^18.0.0
```

### Build Tools
```bash
npm install vite@^5.0.0 typescript@^5.0.0
```

## ⚠️ Dependências Problemáticas

### NÃO instalar:
- `react-leaflet@^5.0.0` - Incompatível com React 18
- `leaflet@^1.8.x` - Versões anteriores podem ter bugs

## 🔧 Comandos de Correção

Se encontrar problemas com as dependências do Leaflet:

```bash
# 1. Remover versões problemáticas
npm uninstall react-leaflet @types/leaflet leaflet

# 2. Instalar versões compatíveis
npm install leaflet@1.9.4 react-leaflet@4.2.1 @types/leaflet@1.9.12

# 3. Limpar cache se necessário
rm -rf node_modules package-lock.json
npm install
```

## 📋 Verificação de Instalação

Para verificar se as dependências estão corretas:

```bash
# Verificar versões instaladas
npm list leaflet
npm list react-leaflet
npm list @types/leaflet

# Resultado esperado:
# leaflet@1.9.4
# react-leaflet@4.2.1
# @types/leaflet@1.9.12
```

## 🆘 Solução de Problemas

### Problema: "Cannot find module 'leaflet'"
**Solução**: Instalar as dependências específicas acima

### Problema: "TypeError: Cannot read property 'Map'"
**Solução**: Verificar se o CSS do Leaflet está importado em `src/index.css`:
```css
@import 'leaflet/dist/leaflet.css';
```

### Problema: Marcadores não aparecem
**Solução**: O código já inclui o fix para os ícones padrão do Leaflet

---

**Data de criação**: Agosto 2025  
**Última atualização**: Versão funcionando com mapa real
