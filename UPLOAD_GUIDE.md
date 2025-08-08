# 📁 Guia do Sistema de Upload e Vinculação de Arquivos

## 🎯 Visão Geral

O sistema de upload do Arqurb permite fazer upload de PDFs, imagens e vincular esses arquivos às pesquisas de forma intuitiva e eficiente.

## 🚀 Como Usar

### 1. **Acesso ao Admin**
- Acesse: `http://localhost:8083/admin`
- Faça login com as credenciais (admin/admin123)

### 2. **Upload de Arquivos**

#### **Método 1: Upload Direto na Aba Mídia**
1. Vá para a aba **"Mídia"**
2. Use os botões:
   - **"Upload Imagens"** para JPG, PNG, etc.
   - **"Upload Documentos"** para PDF, DOC, etc.
3. Selecione múltiplos arquivos de uma vez

#### **Método 2: Upload Rápido nos Formulários**
1. Ao criar/editar uma pesquisa
2. Na seção **"Arquivos Vinculados"**
3. Use os botões pequenos:
   - **"Upload PDF"** - carrega e seleciona automaticamente
   - **"Upload Img"** - carrega e seleciona automaticamente

### 3. **Vinculação de Arquivos**

#### **Ao Criar Nova Pesquisa:**
1. Clique em **"Nova Pesquisa"**
2. Preencha os dados básicos
3. Na seção **"Arquivos Vinculados"**:
   - ✅ **Marque** os arquivos que deseja vincular
   - 🔵 Arquivos recém-carregados aparecem com **"• novo"**
   - 📁 Use upload rápido para carregar e selecionar automaticamente

#### **Ao Editar Pesquisa:**
1. Clique no ícone ✏️ da pesquisa
2. Modifique os dados necessários
3. Ajuste os arquivos vinculados conforme necessário

## 🎨 Interface Visual

### **Indicadores Visuais:**
- 🔵 **Fundo azul claro**: Documentos recém-carregados
- 🟢 **Fundo verde claro**: Imagens recém-carregadas
- ✅ **Checkbox marcado**: Arquivo vinculado à pesquisa
- 📄 **Ícone azul**: Documentos (PDFs, DOCs)
- 🖼️ **Ícone verde**: Imagens (JPG, PNG)

### **Lista de Pesquisas:**
- Mostra arquivos vinculados organizados por tipo
- Cards coloridos para cada arquivo
- Indicação visual de quantos arquivos estão vinculados

## 🔧 Funcionalidades Avançadas

### **Auto-Seleção:**
- Arquivos carregados via "Upload Rápido" são automaticamente selecionados
- Facilita o fluxo de trabalho

### **Preview de Imagens:**
- Na aba "Mídia", imagens mostram preview
- Facilita a identificação dos arquivos

### **Organização:**
- Arquivos organizados por tipo (documento/imagem)
- Busca visual por nome do arquivo
- Data de upload para controle

## 📋 Tipos de Arquivo Suportados

### **Documentos:**
- PDF (.pdf)
- Word (.doc, .docx)
- Texto (.txt)

### **Imagens:**
- JPEG (.jpg, .jpeg)
- PNG (.png)
- GIF (.gif)
- WebP (.webp)
- Outros formatos de imagem

## ⚡ Dicas de Uso

1. **Upload em Lote**: Selecione múltiplos arquivos de uma vez
2. **Nome Descritivo**: Use nomes de arquivo claros e descritivos
3. **Upload Rápido**: Use os botões pequenos nos formulários para economia de tempo
4. **Verificação Visual**: Confira os arquivos vinculados na lista de pesquisas
5. **Backup Regular**: Use a função de backup na aba "Conteúdo"

## 🔍 Verificação

### **Como Verificar se Funcionou:**
1. **Na Lista de Pesquisas**: Veja os cards de arquivos vinculados
2. **No Mapa**: Os pontos devem mostrar dados das pesquisas
3. **Na Página de Pesquisas**: Arquivos do admin devem aparecer

### **Solução de Problemas:**
- **Arquivo não aparece**: Verifique se foi marcado na vinculação
- **Upload falhou**: Verifique o tamanho e formato do arquivo
- **Não salvou**: Certifique-se de clicar em "Salvar" após vincular

## 🎯 Fluxo Recomendado

1. 📤 **Upload** dos arquivos (aba Mídia ou upload rápido)
2. 📝 **Criar/Editar** pesquisa com dados básicos
3. ✅ **Vincular** arquivos relevantes
4. 💾 **Salvar** a pesquisa
5. 🔍 **Verificar** na lista se os arquivos aparecem
6. 🗺️ **Testar** no mapa interativo

---

**💡 O sistema foi projetado para ser intuitivo - explore as funcionalidades e use o método que for mais conveniente para seu fluxo de trabalho!**
