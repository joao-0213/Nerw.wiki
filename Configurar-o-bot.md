# Configurar o bot

**Obs. sobre versionamento**: `X` é a *major* do seu Python e `Y` representa a *minor*.

Exemplo: `pythonXY` é igual a `python39`. `Python X.Y` é igual a `Python 3.9`

## Requerimentos

- Python 3.8 ou superior.
- Um PC capaz de rodar o [Stockfish](https://stockfishchess.org/download/)

## Passos

1. Clone o repositório.

1. Instale todas as dependências do pip (`pipX.Y install -r requirements.txt`)

1. Mova o executável do Stockfish para a pasta *config*, e renomeie o arquivo para `stockfish` (usuários de Windows: lembre-se de deixar o formato `.exe`!)

1. Crie um arquivo chamado *credentials.yaml* na pasta *config*.

1. Use o seguinte esquema no *credentials.yaml*:

```yaml
TOKEN: "token"
PREFIXO: "prefixo"
ENVIROMENT: "STABLE"
OPENSTREETMAP_KEY: "chave do openweather aqui"
SPOTIFY_CLIENT_ID: "o seu Client ID do spotify aqui"
SPOTIFY_SECRET: "o segredo do seu app do spotify"
```
Você pode pegar a sua chave do OpenWeather [aqui](https://openweathermap.org/api)

Existe um [tutorial do Spotify](https://developer.spotify.com/documentation/general/guides/app-settings/#register-your-app) ensinando a como pegar o Client ID e secret. Você não precisa pegar a chave do Spotify e a do OWM, porém o comando `musicrecommend` e o `tempo` não irão funcionar, se as chaves respectivas não forem informadas.

(nota: Se você não for hostear o bot oficial, **nunca** mude o valor de *ENVIROMENT*)

### Passos específicos para UNIX
Você deve instalar os seguintes pacotes usando o seu gerenciador de pacotes preferido (`apt-get`, `yum`, `dnf` ou outro).

- `cairo-devel` (`libcairo2-dev` em sistemas baseados em Debian; `cairo` em MacOS)
- `pythonX.Y-dev` (Exemplo: `python3.9-dev`)
- `ffmpeg`
- `libffi-dev` (Pode ser `libffi-devel` em alguns sistemas)

### Passos específicos para Windows

1. Baixe o [UniConvertor](https://www.amazon.com/clouddrive/share/yryx2jwdJg4xJbZeIRbUco8EZR7tSUc8ttHkY62SOUz)
1. Vá na pasta do UniConvertor (usualmente em `%PROGRAMFILES%\UniConvertor-2.0rc4`) e copie todo o conteúdo da pasta `dlls` até a `%SYSTEMROOT%\System32`
1. Baixe o [ffmpeg](https://ffmpeg.org) e coloque a pasta `bin` no seu PATH.

**Pronto**, a sua instância do bot deve funcionar normalmente! Não se esqueça de dar aquele ping maroto.

![Resultado esperado](https://media.discordapp.net/attachments/597152913655201813/844563118839037972/unknown.png)

# Troubleshooting

## Fiz tudo direitinho mas mesmo assim recebi um PermissionError na hora de rodar :sob: 

Normalmente isso acontece por causa do executável do stockfish.

UNIX:
* Você se esqueceu de dar um `chmod` no executável. vá na pasta *config* e digite no terminal:
    ```sh
    $ chmod 777 ./stockfish
    ```
Se não recebeu nenhum retorno, significa que deu certo!

Windows:
* É meio raro, mas se acontecer você pode digitar no CMD:
    ```bat
    > takeown {SEU NOME DE USUÁRIO} /f stockfish.exe
    ```
Recoloque `{SEU NOME DE USUÁRIO}´ pelo... seu nome de usuário?
