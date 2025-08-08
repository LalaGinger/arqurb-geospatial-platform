# 🔐 Guia do Sistema Administrativo

## 🚀 Como Acessar o Admin

1. **Acesse a página:** `http://localhost:5173/admin`
2. **No cabeçalho do site:** Clique no ícone ⚙️ no canto superior direito
3. **Faça login** com uma das credenciais:

### 🔑 Credenciais de Acesso
- **Usuário:** `admin` | **Senha:** `admin123`
- **Usuário:** `arqurb` | **Senha:** `ufmt2024`
- **Usuário:** `pesquisador` | **Senha:** `pesquisa123`

## 📋 Funcionalidades Disponíveis

### 🗺️ **Aba: Pesquisas**
**O que faz:** Gerencia os pontos de pesquisa que aparecem no mapa

#### ➕ Adicionar Nova Pesquisa
1. Clique em **"Nova Pesquisa"**
2. Preencha os campos:
   - **Título:** Nome da pesquisa
   - **Descrição:** Resumo do que é a pesquisa
   - **Tipo:** Urbano/Rural/Metropolitano (define a cor do marcador)
   - **Latitude/Longitude:** Coordenadas no mapa
   - **Autor:** Responsável pela pesquisa
   - **Conteúdo:** Texto detalhado da pesquisa
3. Clique em **"Salvar"**

#### ✏️ Editar Pesquisa Existente
1. Clique no ícone de lápis ✏️ na pesquisa
2. Modifique os campos necessários
3. Clique em **"Salvar Alterações"**

#### 🗑️ Excluir Pesquisa
1. Clique no ícone de lixeira 🗑️
2. Confirme a exclusão

### 📁 **Aba: Arquivos**
**O que faz:** Gerencia imagens e documentos do site

#### 📸 Upload de Imagens
1. Clique em **"Upload Imagens"**
2. Selecione uma ou várias imagens
3. As imagens aparecerão na galeria

#### 📄 Upload de Documentos
1. Clique em **"Upload Documentos"**
2. Selecione PDFs, DOCs ou TXTs
3. Os documentos aparecerão na lista

#### 🗑️ Excluir Arquivos
1. Clique no ícone de lixeira em qualquer arquivo
2. Confirme a exclusão

### 📊 **Aba: Conteúdo**
**O que faz:** Mostra estatísticas e permite backup

#### 📈 Estatísticas
- **Pesquisas:** Número total de pesquisas cadastradas
- **Imagens:** Quantidade de imagens carregadas
- **Documentos:** Quantidade de documentos carregados
- **Arquivos Vinculados:** Total de arquivos associados às pesquisas

#### 💾 Backup e Restauração
- **Exportar Backup:** Baixa um arquivo JSON com todos os dados
- **Importar Backup:** Carrega dados de um backup anterior

## 🎯 Como os Dados São Salvos

- **Local:** Dados ficam salvos no navegador (localStorage)
- **Persistente:** Dados permanecem mesmo fechando o navegador
- **Por computador:** Cada computador/navegador tem seus próprios dados

## 🔄 Fluxo de Trabalho Recomendado

### Para Adicionar Nova Pesquisa:
1. **Pesquisas** → **Nova Pesquisa**
2. Preencher dados básicos (título, descrição, coordenadas)
3. **Arquivos** → Upload de imagens/documentos relacionados
4. Voltar para **Pesquisas** → Editar para vincular arquivos

### Para Fazer Backup:
1. **Conteúdo** → **Exportar Backup**
2. Salvar arquivo JSON em local seguro
3. Para restaurar: **Importar Backup** → Selecionar arquivo

## 📱 Visualizar Resultados

Após adicionar/editar pesquisas:
1. Vá para a página **"Pesquisas"** do site
2. Vá para a página **"Mapa Interativo"**
3. Os novos pontos aparecerão no mapa
4. Clique nos marcadores para ver as informações

## 🎨 Cores dos Marcadores

- 🔵 **Azul:** Pesquisas urbanas
- 🟢 **Verde:** Pesquisas rurais
- 🟣 **Roxo:** Pesquisas metropolitanas

## ⚠️ Dicas Importantes

### 📍 Coordenadas
- Use **latitude negativa** para sul (ex: -15.6014)
- Use **longitude negativa** para oeste (ex: -56.0979)
- Para Mato Grosso: Lat ~-15, Long ~-56

### 💾 Backup
- **Faça backup regularmente** dos dados
- Backup é essencial antes de atualizar o sistema
- Use **Exportar Backup** na aba Conteúdo

### 🔐 Segurança
- **Sair sempre** do admin após usar
- Dados ficam visíveis para quem tem acesso ao navegador
- Em produção, implementar autenticação real

## 🆘 Resolução de Problemas

### Dados Não Aparecem no Mapa
1. Verificar se as coordenadas estão corretas
2. Atualizar a página do mapa (F5)
3. Verificar se o tipo está selecionado

### Perdeu Dados
1. Verificar se está no mesmo navegador/computador
2. Importar backup se disponível
3. Dados ficam no localStorage do navegador

### Não Consegue Fazer Login
1. Verificar credenciais (maiúsculo/minúsculo)
2. Usar uma das 3 combinações disponíveis
3. Limpar cache do navegador se necessário

---

**🎯 Com este sistema, você pode:**
- ✅ Adicionar novas pesquisas que aparecem no mapa
- ✅ Fazer upload de imagens e documentos
- ✅ Editar informações existentes
- ✅ Fazer backup de todos os dados
- ✅ Gerenciar todo o conteúdo do portal

**📞 Suporte:** Consulte este guia ou a documentação técnica para mais detalhes.
