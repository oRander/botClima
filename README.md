# 🌦️ RandBot: bot de clima para Discord

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![discord.py](https://img.shields.io/badge/discord.py-5865F2?style=flat-square&logo=discord&logoColor=white)

O **RandBot** é um bot para Discord que informa o clima atual e a previsão do tempo de uma cidade. Foi construído em Python com as bibliotecas `discord.py` e `python-weather`.

## ✨ Comandos

| Comando | O que faz |
| --- | --- |
| `!iniciar` | Envia uma mensagem de boas-vindas |
| `!clima` | Pede a cidade (formato `Cidade, UF`) e responde com o clima e a previsão |

## 🚀 Como rodar

1. Instale as dependências:

   ```bash
   pip install discord.py python-weather pytz
   ```

2. Crie um bot no [Discord Developer Portal](https://discord.com/developers) e copie o token.
3. Em `main.py`, substitua `"SEU_TOKEN_AQUI"` pelo token do bot. Não publique o token no repositório.
4. Inicie o bot:

   ```bash
   python main.py
   ```

5. Convide o bot para o seu servidor e use os comandos acima.

## 🧭 Desafios do projeto

O caminho até a versão final passou por várias tentativas, que ajudaram a entender as limitações de cada serviço:

- **APIs de clima:** a API do [Climatempo](https://advisor.climatempo.com.br/) limitava o acesso a um único município; o cadastro na [Meteomatics](https://www.meteomatics.com/) falhou por erro técnico do próprio serviço; e o plano gratuito da [OpenWeather](https://openweathermap.org/) não atendia ao projeto. A escolha final foi a biblioteca gratuita [python-weather](https://pypi.org/project/python-weather/).
- **Plataforma do bot:** a primeira versão seria no WhatsApp com [Twilio](https://www.twilio.com/pt-br), mas a ferramenta só permitia um contato por vez. No Telegram, os comandos liam apenas a primeira palavra após a barra, o que impedia buscar cidades com nome composto. O Discord acabou sendo a plataforma que atendeu ao objetivo.

## 🤝 Contribuição

Sugestões e pull requests são bem-vindos.

---

Feito por [Rander Carneiro](https://github.com/oRander)
