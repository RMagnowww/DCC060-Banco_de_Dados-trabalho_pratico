# Sistema de Gestão de Streaming de Músicas

Trabalho prático da disciplina **DCC060 — Banco de Dados**, desenvolvido pelo **Grupo 16**.

O projeto modela o banco de dados de uma plataforma de streaming e aborda conceitos de modelagem conceitual e lógica, álgebra relacional, consultas SQL, visões, gatilhos, índices e uma aplicação web simples em Flask.

<div align="center">
  <img src="grupo16_E6/der.png" alt="Diagrama Entidade-Relacionamento" width="900">
</div>

## Sobre o sistema

O modelo representa usuários, ouvintes, artistas, assessores, empresas musicais, bandas, músicas, singles, álbuns, gêneros, playlists, favoritos e reproduções.

O trabalho inclui:

- Modelagem entidade-relacionamento e modelo lógico;
- 12 consultas em álgebra relacional;
- Criação e carga de dados em PostgreSQL;
- Consultas SQL com junções, subconsultas, divisão e agregações;
- Visões para diferentes perfis de usuário;
- Gatilhos para regras de negócio;
- Índices e experimentos de plano de execução;
- Protótipo web para consultar e cadastrar músicas.

## Protótipo web

A aplicação permite:

- Buscar músicas por título, álbum, artista/compositor, gênero e duração;
- Cadastrar músicas com artista principal e compositor;
- Validar regras de negócio diretamente pelo PostgreSQL.

## Estrutura

```text
grupo16_E6/
├── der.png                  # Diagrama Entidade-Relacionamento
├── modelo.brM3              # Modelo do brModelo
├── algebra/                 # Consultas em álgebra relacional
├── sql/                     # Esquema, carga, consultas, visões e gatilhos
├── app/                     # Aplicação Flask
├── relatorio_final.pdf      # Relatório completo
└── slides.pdf               # Apresentação do trabalho
```

## Como executar

### Pré-requisitos

- PostgreSQL 14 ou superior;
- Python 3.10 ou superior.

### 1. Criar o banco

Execute os scripts desta pasta na ordem indicada:

```sql
01_esquema.sql
02_carga.sql
05_visoes.sql
06_triggers.sql
07_indices.sql
```

Os arquivos `03_verificacao.sql` e `04_consultas.sql` podem ser usados para testes e consultas adicionais.

### 2. Configurar e iniciar a aplicação

```powershell
cd grupo16_E6/app
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
pip install -r requirements.txt
python app.py
```

A aplicação estará disponível em `http://127.0.0.1:5000`.

Por padrão, a conexão usa:

```text
Banco: streaming_musicas
Usuário: postgres
Senha: postgres
Host: localhost
Porta: 5432
```

Para usar outras configurações, defina as variáveis `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER` e `PGPASSWORD`.

## Tecnologias

- PostgreSQL
- Python
- Flask
- psycopg2
- HTML/CSS

## Documentação

- [Instruções da aplicação](grupo16_E6/app/LEIAME.md)
- [Consultas em álgebra relacional](grupo16_E6/algebra/consultas_ar.md)
- [Relatório final](grupo16_E6/relatorio_final.pdf)
- [Slides](grupo16_E6/slides.pdf)