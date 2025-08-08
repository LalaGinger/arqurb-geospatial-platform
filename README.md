
# 🏛️ Arqurb - Portal de Arquitetura e Urbanismo

Um portal interativo para visualização e análise de pesquisas em arquitetura e urbanismo do estado de Mato Grosso, com foco em desenvolvimento territorial sustentável e preservação do patrimônio.

## 🎯 Sobre o Projeto

O **Arqurb** é uma plataforma web moderna que permite:

- 📊 **Visualização de pesquisas** em arquitetura e urbanismo
- 🗺️ **Mapas interativos** com pontos de interesse georreferenciados
- 🏘️ **Análise territorial** de áreas urbanas, rurais e metropolitanas
- 📱 **Interface responsiva** para desktop, tablet e mobile
- 🎨 **Design moderno** com componentes UI profissionais

## 🌟 Funcionalidades Principais

### 🗺️ Sistema de Mapas Interativos
- **Mapa base**: OpenStreetMap com tiles de alta qualidade
- **Marcadores coloridos** por tipo de área:
  - 🔵 **Azul**: Áreas urbanas
  - 🟢 **Verde**: Áreas rurais  
  - 🟣 **Roxo**: Áreas metropolitanas
- **Popups informativos** com detalhes das pesquisas
- **Controles de navegação** e zoom
- **Legenda visual** explicativa

### 📋 Páginas e Seções
- 🏠 **Home**: Apresentação e visão geral
- 🔍 **Pesquisas**: Catálogo interativo de estudos
- 🗺️ **Mapa Interativo**: Visualização cartográfica completa
- 🔧 **Extensões**: Ferramentas e recursos adicionais
- ℹ️ **Sobre**: Informações do projeto
- 🔐 **Admin**: Painel administrativo para gerenciar conteúdo

### 🎨 Interface e UX
- **Design responsivo** para todos os dispositivos
- **Tema escuro/claro** adaptável
- **Componentes modernos** com shadcn/ui
- **Animações suaves** e transições
- **Acessibilidade** seguindo padrões WCAG

## 🚀 Tecnologias Utilizadas

### Frontend
- **React 18** - Framework principal
- **TypeScript** - Tipagem estática
- **Vite** - Build tool e dev server
- **Tailwind CSS** - Framework de estilização

### Mapas e Geolocalização
- **Leaflet 1.9.4** - Biblioteca de mapas
- **React Leaflet 4.2.1** - Integração React + Leaflet
- **OpenStreetMap** - Dados cartográficos

### UI/UX
- **shadcn/ui** - Componentes UI profissionais
- **Lucide React** - Ícones modernos
- **Radix UI** - Primitivos acessíveis

## 📦 Instalação e Execução

### Pré-requisitos
- Node.js 18+ 
- npm ou Bun
- Git

### Passos rápidos
```bash
# 1. Clone o repositório
git clone <URL_DO_REPOSITORIO>
cd Arqurb

# 2. Instale as dependências
npm install

# 3. Execute o projeto
npm run dev

# 4. Acesse no navegador
# http://localhost:5173
```

> 📋 **Para instruções detalhadas**, consulte o arquivo [SETUP.md](./SETUP.md)

## 🗺️ Pontos de Pesquisa Incluídos

O sistema já inclui dados reais de pesquisas em Mato Grosso:

1. **Centro Histórico de Cuiabá**
   - Análise do patrimônio arquitetônico
   - Estudos de revitalização urbana

2. **Região Metropolitana do Vale do Rio Cuiabá**
   - Expansão urbana e impactos ambientais
   - Planejamento territorial

3. **Chapada dos Guimarães**
   - Desenvolvimento territorial sustentável
   - Preservação ambiental

4. **Pantanal - Poconé**
   - Ocupação territorial responsável
   - Estudos de preservação

## 🔧 Scripts Disponíveis

```bash
npm run dev      # Servidor de desenvolvimento
npm run build    # Build para produção
npm run preview  # Visualizar build
npm run lint     # Verificar código
```

## 🔐 Sistema Administrativo

O projeto inclui um painel administrativo completo para gerenciar conteúdo:

### 🚀 Acesso ao Admin
- **URL:** `http://localhost:5173/admin`
- **Link discreto:** Ícone ⚙️ no cabeçalho do site

### 🔑 Credenciais de Teste
- **admin** / admin123
- **arqurb** / ufmt2024  
- **pesquisador** / pesquisa123

### 📊 Funcionalidades do Admin
- **Gerenciar Pesquisas**: Adicionar, editar e excluir pontos no mapa
- **Upload de Arquivos**: Imagens e documentos para as pesquisas
- **Backup/Restauração**: Exportar e importar dados completos
- **Estatísticas**: Visualizar métricas do conteúdo

> 📋 **Guia detalhado**: Consulte [ADMIN_GUIDE.md](./ADMIN_GUIDE.md) para instruções completas

## 📱 Compatibilidade

- ✅ **Desktop**: Chrome, Firefox, Safari, Edge
- ✅ **Mobile**: iOS Safari, Chrome Mobile
- ✅ **Tablet**: iPad, Android tablets
- ✅ **Responsivo**: Todas as resoluções

## 🤝 Contribuição

Este é um projeto acadêmico focado em pesquisas de arquitetura e urbanismo. Para contribuir:

1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/nova-funcionalidade`)
3. Faça commit (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/nova-funcionalidade`)
5. Abra um Pull Request

## 📄 Licença

Este projeto é desenvolvido para fins acadêmicos e de pesquisa.

## 🔗 Links Úteis

- [Documentação do React](https://reactjs.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Leaflet](https://leafletjs.com/)
- [shadcn/ui](https://ui.shadcn.com/)

---

**Desenvolvido por Laysla Maximiano para pesquisas em Arquitetura e Urbanismo**

