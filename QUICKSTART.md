# ✅ Checklist de Configuração Rápida

Use este checklist para configurar o projeto em um novo computador:

## 📋 Pré-instalação

- [ ] **Node.js 18+** instalado ([nodejs.org](https://nodejs.org/))
- [ ] **Git** instalado ([git-scm.com](https://git-scm.com/))
- [ ] **Editor de código** (VS Code recomendado)

## 🚀 Instalação

### 1. Clone e acesse o projeto
```bash
git clone <URL_DO_REPOSITORIO>
cd Arqurb
```

### 2. Instale as dependências
```bash
npm install
```

### 3. Execute o projeto
```bash
npm run dev
```

### 4. Teste no navegador
- [ ] Acesse `http://localhost:5173` (ou porta mostrada)
- [ ] Verifique se a página inicial carrega
- [ ] Teste a navegação entre páginas
- [ ] **IMPORTANTE**: Teste se os mapas carregam nas páginas "Pesquisas" e "Mapa Interativo"

## 🗺️ Verificação dos Mapas

- [ ] Página **Pesquisas**: Mapa carrega com marcadores coloridos
- [ ] Página **Mapa Interativo**: Mapa carrega com pontos de MT
- [ ] **Zoom** funciona (botões + e -)
- [ ] **Marcadores** são clicáveis e mostram popups
- [ ] **Legenda** aparece no canto superior direito

## ⚠️ Se algo der errado

### Mapas não carregam / Tela branca:
```bash
# Reinstalar dependências do Leaflet
npm uninstall react-leaflet @types/leaflet leaflet
npm install leaflet@1.9.4 react-leaflet@4.2.1 @types/leaflet@1.9.12
npm run dev
```

### Erro de dependências:
```bash
# Limpar e reinstalar tudo
rm -rf node_modules package-lock.json
npm install
npm run dev
```

### Porta em uso:
- O Vite escolhe automaticamente outra porta (5174, 5175, etc.)
- Verifique o terminal para a URL correta

## 📱 Teste Final

- [ ] **Desktop**: Interface responsiva funciona
- [ ] **Mobile** (F12 > Device Mode): Layout se adapta
- [ ] **Navegação**: Todas as páginas carregam
- [ ] **Mapas**: Funcionam em todas as resoluções

## 🎯 Resultado Esperado

✅ **Sucesso**: Você deve ver:
- Portal com 5 páginas navegáveis
- Mapas reais do Mato Grosso funcionando
- Interface moderna e responsiva
- Marcadores interativos com popups

---

**🆘 Se precisar de ajuda**: Consulte [SETUP.md](./SETUP.md) para instruções detalhadas
