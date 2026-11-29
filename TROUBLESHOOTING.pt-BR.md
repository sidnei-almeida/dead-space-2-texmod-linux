# Problemas comuns

🇺🇸 [Read in English](TROUBLESHOOTING.md) · [Voltar ao README](README.pt-BR.md)

O DS2TexInject é feito e testado no **Linux (Proton) com DXVK**. A maioria dos problemas abaixo tem solução rápida. Se o seu não estiver aqui, [abra uma issue](https://github.com/sidnei-almeida/dead-space-2-texmod-linux/issues) e anexe o `DS2TexInject.log`.

## O mod não carrega

| Problema | Solução |
|---|---|
| **Windows: nada muda, o F10 não faz nada e não aparece log** | Atualize para a v1.5.0 ou mais nova: rode o instalador de novo. O plugin da v1.4.1 precisava de um arquivo que o Windows não tem, e o Windows se recusava a carregá-lo. |
| **Windows: o log para logo depois de `d3dx9_43: ok` e nada muda** | Em alguns PCs o plugin não consegue interceptar o Direct3D 9 do próprio Windows. Rode o jogo com **DXVK**, que é a configuração em que o DS2TexInject é testado: baixe a versão mais recente do [DXVK](https://github.com/doitsujin/dxvk/releases), abra o arquivo e copie o `x32\d3d9.dll` para a pasta do Dead Space 2, ao lado do `deadspace2.exe` (o jogo é de 32 bits, então tem que ser o da pasta `x32`). Para voltar, apague esse `d3d9.dll`. Se você usa ReShade, instale ele para **Vulkan** em vez de Direct3D 9, porque o DXVK precisa do lugar do `d3d9.dll`. |
| **O arquivo `DS2TexInject.log` não aparece** | No Windows, olhe primeiro em `%LOCALAPPDATA%\DS2TexInject\`: quando a pasta do jogo é protegida (`C:\Program Files`), o log vai para lá. Se também não estiver lá, o plugin não está carregando. Confira se o `dinput8.dll` (seu ASI loader) está na pasta do jogo, se o `plugins/DS2TexInject.asi` existe e se a opção de inicialização do [Passo 2](README.pt-BR.md#passo-2-opção-de-inicialização-no-steam) está configurada. |
| **O log não tem linhas `MATCH`** | Confira se você rodou o `ds2tex.py` e se a pasta `texmod/_cache/` tem arquivos. Jogue um pouco também: os trajes e as armas só aparecem mais adiante no jogo. |

## Desempenho e estabilidade

| Problema | Solução |
|---|---|
| **O jogo fecha sozinho depois de um tempo** | O Dead Space 2 é um jogo de 32 bits e pode ficar sem memória com muitas texturas 4K. Coloque `Pool=default` no [`DS2TexInject.ini`](README.pt-BR.md#configurações-ds2texinjectini) ou remova alguns pacotes. |
| **O jogo engasga ao entrar em áreas novas** | Confira se está na v1.3.0 ou mais nova (`LoadBudget` no `DS2TexInject.ini`) e se o Pillow está instalado, e rode o `ds2tex.py` de novo para deixar todas as texturas prontas. Se ainda engasgar, baixe o `LoadBudget` para `2`. Parte do engasgo na primeira visita é o DXVK compilando shaders; deixe o pré-cache de shaders do Steam ligado e isso diminui conforme você joga. |
| **Windows: o jogo roda mal com DXVK** | O DXVK traduz o Direct3D 9 para Vulkan, então depende do driver Vulkan da sua placa. Atualize o driver de vídeo primeiro. O DXVK 2.x pede Vulkan 1.3: em placas mais antigas, use o [DXVK 1.10.3](https://github.com/doitsujin/dxvk/releases/tag/v1.10.3). Se for engasgo em áreas novas, e não FPS baixo o tempo todo, são shaders compilando (no Windows não tem o pré-cache de shaders da Steam para o DXVK); o [dxvk-gplasync](https://gitlab.com/Ph42oN/dxvk-gplasync) diminui bastante. Se o DXVK nem abre, sua placa não tem suporte a Vulkan. |
| **Ainda tem serrilhado de longe** | Parte disso é o motor de 2011 (hastes finas, cabos, grades). Renderizar em resolução maior ajuda: na opção do gamescope, use 1,5x ou 2x a resolução da tela em `-w`/`-h` (por exemplo `-w 5160 -h 2160` numa tela 3440x1440) e escolha a mesma resolução nas opções de vídeo do jogo. |

## Texturas

| Problema | Solução |
|---|---|
| **Alguma textura ficou estranha** | Aperte **F10** para confirmar que é o pacote que causa isso. Depois abra uma issue dizendo qual é o pacote. |
| **Qualquer outra coisa** | Abra uma issue (botão abaixo) e anexe o `DS2TexInject.log`. |

<p align="center"><a href="https://github.com/sidnei-almeida/dead-space-2-texmod-linux/issues"><img alt="Precisa de ajuda Abrir issue" src="https://img.shields.io/badge/Precisa%20de%20ajuda-Abrir%20issue-ff5a3c?style=for-the-badge&labelColor=0d1a1f&logo=github&logoColor=white"></a></p>
