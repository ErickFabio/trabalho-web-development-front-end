# Projeto Web Programming Back-End

## Objetivo
Listear os estados do Brasil com suas respectivas cidades e dados IBGE para aplicações web.

## Estrutura dos Dados

O arquivo `estados_cidades.js` contém um objeto `listaDeEstados` com:

- `pais`: 'Brasil'
- `estados`: array de objetos contendo:
  - `sigla`: Código do estado (ex: 'SP', 'MG', 'RJ')
  - `nome`: Nome completo do estado
  - `capital`: Capital do estado
  - `regiao`: Região do país (Norte, Nordeste, Sudeste, Sul, Centro-Oeste)
  - `cidades`: array de objetos com:
    - `nome`: Nome da cidade
    - `id`: Código IBGE da cidade

## Exemplos de Dados

```javascript
{
  sigla: 'SP',
  nome: 'Sao Paulo',
  capital: 'São Paulo',
  regiao: 'Sudeste',
  cidades: [
    { nome: 'São Paulo', id: '3829' },
    { nome: 'Adamantina', id: '3267' },
    { nome: 'Adolfo', id: '3268' },
    // ... mais cidades
  ]
}
```

## Como Executar

1. Abra o arquivo `estados_cidades.js` em um editor de código ou IDE
2. Execute com Node.js:
   ```bash
   node -e "console.log(require('./estados_cidades.js').listaDeEstados.estados.length + ' estados')"
   ```
3. Ou utilize em um navegador incluindo o script em uma página HTML

## Funcionalidades

- Lista completa de todos os estados brasileiros
- Dados estruturados para fácil integração
- Códigos IBGE oficiais para cada cidade
- Organização por região do país

## Tecnologias Utilizadas

- JavaScript (ES6+)
- Dados estruturados em formato de objeto aninhado
- IDs IBGE padronizados