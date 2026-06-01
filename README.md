# 🏛️ Consulta Política Brasil

Aplicativo web para consulta de histórico, escândalos e investigações de políticos e partidos políticos brasileiros.

## 🔍 Funcionalidades

- Busca por **nome de político** ou **sigla/nome de partido**
- Exibe escândalos e investigações conhecidas
- Mostra histórico de cargos ocupados
- Estimativa de envolvimentos em corrupção
- Informações atualizadas via pesquisa na internet (API Claude + web search)

## 🚀 Como usar

1. Clone o repositório:
   ```bash
   git clone https://github.com/SEU_USUARIO/consulta-politica-brasil.git
   ```

2. Abra o arquivo `index.html` em qualquer editor e substitua `SUA_CHAVE_AQUI` pela sua chave da API Anthropic:
   ```js
   const ANTHROPIC_API_KEY = "sk-ant-...";
   ```

3. Abra o `index.html` no navegador.

> ⚠️ **Atenção:** Nunca exponha sua chave de API publicamente. Para uso em produção, use um backend para proteger a chave.

## 🛠️ Tecnologias

- HTML, CSS e JavaScript puro (sem dependências)
- [API Anthropic Claude](https://www.anthropic.com/) com web search integrado
- Font Awesome para ícones

## 📋 Exemplos de busca

| Tipo | Exemplos |
|------|----------|
| Político | Lula, Bolsonaro, Sergio Moro, Eduardo Cunha |
| Partido | PT, PL, MDB, PSDB, PP, União Brasil |

## ⚖️ Aviso Legal

As informações exibidas são obtidas via pesquisa na internet e podem estar desatualizadas. Consulte sempre fontes oficiais como **TSE**, **STF** e **TCU** para confirmação.

## 📄 Licença

MIT
