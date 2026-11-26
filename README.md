# Arqurb — Geospatial Research Platform

**Geospatial interfaces / Architecture & urbanism / UI engineering**

Portal acadêmico concebido para visualização de pesquisas em arquitetura e urbanismo de Mato Grosso, com mapas interativos, organização territorial e gestão demonstrativa de conteúdo.

## Project overview

- Mapas com Leaflet e OpenStreetMap, marcadores por categoria territorial e popups informativos.
- Catálogo de pesquisas e interface administrativa descritos na documentação.
- Componentes reutilizáveis, temas claro/escuro e layouts responsivos.

## Technical stack

| Domain | Technologies |
| --- | --- |
| Web | React 18 · TypeScript · Vite |
| Interface | Tailwind CSS · Radix UI · shadcn/ui · Lucide |
| Mapping | Leaflet · React Leaflet · OpenStreetMap |
| Forms & data | React Hook Form · Zod · TanStack Query |

## Repository status

> [!NOTE]
> A versão pública atual contém documentação, arquivos de configuração e manifesto de dependências. A árvore consultada não contém o diretório de código-fonte da aplicação. Portanto, este repositório deve ser tratado como documentação de projeto, não como uma demonstração executável completa.

## Architecture & data

A documentação descreve uma aplicação cliente com armazenamento local no navegador e um painel administrativo demonstrativo. Para produção, a solução necessita de autenticação e autorização no servidor, persistência compartilhada, validação de uploads e revisão de privacidade.

## Documentation

- [Setup](SETUP.md)
- [Dependencies](DEPENDENCIES.md)
- [Administrative guide](ADMIN_GUIDE.md)
- [Upload guide](UPLOAD_GUIDE.md)
- [Validation](VALIDATION.md)

Não utilize credenciais demonstrativas em ambientes reais nem dados pessoais em testes.

---

Developed by Laysla Maximiano · Academic research project
