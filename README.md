# Pipocômetro — releases oficiais

Binários oficiais do **Pipocômetro** para Android. O código-fonte é privado.

> 🧪 **Pipocômetro Lab** é o app de teste. O app de produção ainda não foi publicado.

## Baixar

[⬇️ Baixar o APK mais recente do Lab](https://github.com/pablocastrobarbosa/pipocometro-releases/releases/latest/download/pipocometro-lab.apk)

- Pacote: `com.pscs.pipocometro.lab`
- Android 7+ (arm64)
- Tamanho: ~34,8 MB
- O SHA-256 e as notas de cada versão ficam na página de [Releases](https://github.com/pablocastrobarbosa/pipocometro-releases/releases).

## O que é o Lab

O Lab é o app de teste permanente do Pipocômetro. Ele usa a mesma base do app final, mas
aponta para o ambiente de staging (API no Render e banco no Neon). Como o pacote é diferente,
ele pode ficar instalado lado a lado com o app de produção e usa dados separados.

### Limitações

- A API no Render free hiberna; a primeira conexão pode demorar ~30–60 s.
- O banco de teste fica no Neon (plano free) e os dados podem ser apagados sem aviso.
- Não use dados reais, nem senhas que você usa em outros serviços.
- O login Google está habilitado no Lab, com um client Android próprio; e-mail e senha
  também funcionam.
- O push nativo está desativado no Lab; nenhuma notificação é registrada.
- A atualização é manual no APK sideload: use **Sobre → Atualizações → Verificar atualização**.
  Na Google Play (futuro), a loja gerencia as atualizações.

## Atualizações

- **APK sideload:** o botão **Verificar atualização** (em Sobre) consulta o manifesto
  `version.json` deste repositório, compara o `versionCode` e abre o download no navegador.
  A instalação é confirmada por você.
- **Google Play:** quando o app for publicado, a própria loja gerencia as atualizações. O
  mesmo botão detecta a instalação pela Play e abre a ficha do app na loja.

## Como instalar

1. Baixe o APK no celular.
2. Ao abrir, permita a instalação de apps de fontes desconhecidas para o navegador ou
   gerenciador de arquivos.
3. Instale e abra o **Pipocômetro Lab**.

## Privacidade e contato

- [Política de privacidade](https://pipocometro-site.onrender.com/privacidade.html)
- Contato: pipocometro.app@gmail.com
- CNPJ: 31.074.641/0001-14

## Produção

O app de produção (`com.pscs.pipocometro`) será publicado aqui quando a API de produção
estiver estável. Este repositório contém apenas binários e notas; o código-fonte não é
público.
