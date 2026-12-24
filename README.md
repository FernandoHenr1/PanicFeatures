# PanicFeatures — Nando Features

Repositório de distribuição do Nando Features para Windows. Os executáveis são publicados em **Releases**.

## Download

[Baixar a versão mais recente — Nando-Features.exe](https://github.com/FernandoHenr1/PanicFeatures/releases/latest/download/Nando-Features.exe)

Consulte as [notas das versões](https://github.com/FernandoHenr1/PanicFeatures/releases) para acompanhar as mudanças.

## Primeira instalação

1. Baixe o arquivo `Nando-Features.exe` pelo link acima.
2. Coloque-o em uma pasta própria e gravável. Mantenha o nome original do arquivo.
3. Abra o EXE. Ele prepara a pasta `Programa` com os componentes necessários.
4. Aguarde a verificação inicial e entre com seu login e sua licença habituais.

Quem usa uma versão anterior ao atualizador precisa receber esse novo EXE uma vez. As versões com atualização automática verificam as próximas entregas ao abrir.

## Atualizações automáticas

Ao abrir o executável principal, o programa consulta o Release estável mais recente antes do vídeo, login e painel. Quando existe uma versão mais nova, ele baixa o EXE, confere versão, tamanho e SHA-256, guarda backup e instala os componentes alterados.

- A checagem inicial exige internet. Se falhar, é possível tentar novamente ou sair.
- Feche as outras janelas do Nando Features da mesma pasta antes de atualizar.
- Mantenha a pasta `Programa` junto do executável.
- As configurações locais são preservadas. Os arquivos substituídos ficam em `Atualizacoes/backup-*`.
- Abra o `Nando-Features.exe` da raiz da pasta para passar pelo atualizador.

## Integridade e segurança

O SHA-256 do EXE está disponível nos metadados de cada Release. O atualizador compara o download com esse valor obtido pela API HTTPS do GitHub; o hash na descrição permite conferência manual.

A versão atual ainda não possui assinatura digital Authenticode nem exige assinatura independente do publicador. A validação de integridade não substitui essa autenticação. A distribuição depende da segurança da conta e do repositório que publicam os Releases.

## Histórico

Veja o [CHANGELOG](CHANGELOG.md) para o registro das entregas. Este repositório contém documentação pública e arquivos de distribuição nos Releases; não inclui configurações pessoais, credenciais ou os fontes privados do programa.
