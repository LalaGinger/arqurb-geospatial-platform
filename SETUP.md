# 🗺️ Arqurb - Guia de Configuração e Instalação

## 📋 Pré-requisitos

Antes de começar, certifique-se de ter instalado em seu computador:

- **Node.js** (versão 18 ou superior) - [Download aqui](https://nodejs.org/)
- **npm** (vem com o Node.js) ou **Bun** (opcional) - [Download Bun](https://bun.sh/)
- **Git** - [Download aqui](https://git-scm.com/)

## 🚀 Instalação Rápida

### 1. Clone o projeto
```bash
git clone <URL_DO_SEU_REPOSITORIO>
cd Arqurb
```

### 2. Instale as dependências
```bash
npm install
```

**Ou usando Bun:**
```bash
bun install
```

### 3. Execute o projeto
```bash
npm run dev
```

**Ou usando Bun:**
```bash
bun dev
```

### 4. Acesse no navegador
Abra seu navegador e acesse: `http://localhost:5173` (ou a porta mostrada no terminal)

## 🔧 Dependências Principais

Este projeto utiliza as seguintes tecnologias:

- **React 18** - Framework principal
- **TypeScript** - Linguagem de programação
- **Vite** - Build tool e dev server
- **Tailwind CSS** - Estilização
- **shadcn/ui** - Componentes UI
- **React Leaflet 4.2.1** - Mapas interativos
- **Leaflet 1.9.4** - Biblioteca de mapas

## 📁 Estrutura do Projeto

```
Arqurb/
├── src/
│   ├── components/          # Componentes reutilizáveis
│   │   ├── ui/             # Componentes shadcn/ui
│   │   ├── Header.tsx      # Cabeçalho
│   │   ├── Footer.tsx      # Rodapé
│   │   └── RealInteractiveMap.tsx  # Mapa interativo
│   ├── pages/              # Páginas principais
│   │   ├── Home.tsx        # Página inicial
│   │   ├── Pesquisas.tsx   # Página de pesquisas
│   │   ├── MapaInterativo.tsx  # Mapa geral
│   │   ├── Extensoes.tsx   # Extensões
│   │   └── Sobre.tsx       # Sobre o projeto
│   ├── lib/                # Utilitários
│   ├── hooks/              # Hooks customizados
│   └── assets/             # Imagens e recursos
├── public/                 # Arquivos públicos
└── package.json           # Dependências e scripts
```

## 🗺️ Funcionalidades do Mapa

O sistema de mapas inclui:

- **Mapa base**: OpenStreetMap
- **Marcadores interativos** com diferentes cores:
  - 🔵 Azul: Áreas urbanas
  - 🟢 Verde: Áreas rurais
  - 🟣 Roxo: Áreas metropolitanas
- **Popups informativos** com detalhes das pesquisas
- **Controles de zoom** e navegação
- **Legenda visual** explicativa

## 🛠️ Scripts Disponíveis

```bash
# Executar em modo desenvolvimento
npm run dev

# Fazer build para produção
npm run build

# Visualizar build de produção
npm run preview

# Linting do código
npm run lint
```

## 🔍 Resolução de Problemas

### Problema: Erro de dependências do React Leaflet
**Solução:**
```bash
npm uninstall react-leaflet @types/leaflet leaflet
npm install leaflet@1.9.4 react-leaflet@4.2.1 @types/leaflet@1.9.12
```

### Problema: Mapa não carrega ou aparece em branco
**Soluções:**
1. Verifique se todas as dependências estão instaladas
2. Limpe o cache: `rm -rf node_modules package-lock.json && npm install`
3. Reinicie o servidor de desenvolvimento

### Problema: Erro de CSS do Leaflet
**Solução:** Verifique se o import do CSS está presente em `src/index.css`:
```css
@import 'leaflet/dist/leaflet.css';
```

### Problema: Porta já em uso
O Vite tentará automaticamente outras portas (5174, 5175, etc.). Verifique o terminal para a URL correta.

## 🌐 Configuração para Produção

### 1. Build do projeto
```bash
npm run build
```

### 2. Teste do build
```bash
npm run preview
```

### 3. Deploy
O diretório `dist/` contém os arquivos prontos para deploy em qualquer servidor web.

## 📱 Responsividade

O projeto é totalmente responsivo e funciona em:
- 💻 Desktop (1024px+)
- 📱 Tablet (768px - 1023px)
- 📱 Mobile (até 767px)

## 🎨 Personalização

### Alterar cores do tema
Edite o arquivo `tailwind.config.ts` para personalizar as cores.

### Adicionar novos pontos no mapa
Edite o array `researchPoints` em `src/components/RealInteractiveMap.tsx`.

### Modificar layout
Os componentes UI estão em `src/components/ui/` e seguem o padrão shadcn/ui.

## 📞 Suporte

Se encontrar problemas:

1. Verifique se todas as dependências estão instaladas corretamente
2. Confirme que está usando Node.js 18+
3. Limpe o cache e reinstale as dependências
4. Verifique se não há conflitos de porta

## 🏗️ Tecnologias Utilizadas

- **Frontend**: React 18 + TypeScript
- **Styling**: Tailwind CSS + shadcn/ui
- **Maps**: Leaflet + React Leaflet
- **Build**: Vite
- **Package Manager**: npm/Bun
- **Linting**: ESLint

---

**Última atualização:** Agosto 2025  
**Versão:** 1.0.0
