# Importador CSV → Supabase

Aplicação web para importar arquivos CSV para o Supabase com mapeamento automático de colunas.

## 🚀 Como rodar localmente

### Opção 1: Usando Python (Recomendado)

1. Abra o terminal na pasta do projeto
2. Execute:
   ```bash
   python server.py
   ```
   ou
   ```bash
   python3 server.py
   ```

3. O navegador abrirá automaticamente em `http://localhost:8000`

### Opção 2: Usando Node.js

Se você tem Node.js instalado:

```bash
npx http-server -p 8000 -o
```

### Opção 3: Usando PHP

Se você tem PHP instalado:

```bash
php -S localhost:8000
```

## 📋 Requisitos

- Python 3.x (para usar o servidor incluído)
- Navegador web moderno
- Conta no Supabase com as funções configuradas:
  - `app_list_tables()` - lista tabelas permitidas
  - `app_list_columns(p_table)` - lista colunas de uma tabela
  - `app_truncate_table(p_table)` - limpa uma tabela

## 🔧 Configuração do Supabase

Antes de usar, você precisa configurar as funções no Supabase. Execute o SQL necessário no seu projeto Supabase.

## 📝 Uso

1. Conecte ao Supabase (URL e Anon Key)
2. Selecione uma tabela
3. Carregue as colunas da tabela
4. Selecione um arquivo CSV
5. Faça o auto-mapeamento
6. Revise o preview
7. Limpe e envie os dados

## ⚠️ Nota

O arquivo HTML precisa ser servido via HTTP (não pode ser aberto diretamente com `file://`) devido a restrições de segurança do navegador.

