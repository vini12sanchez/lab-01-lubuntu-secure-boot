# Lab 01 — Lubuntu e Secure Boot

## Objetivo

Instalar e validar o Lubuntu em um notebook Positivo, investigando um problema de reconhecimento do Wi-Fi e documentando o processo de diagnóstico e solução.

## Ambiente

- Notebook: Positivo Motion
- Sistema: Lubuntu
- Firmware: UEFI
- Placa Wi-Fi: Realtek RTL8723BS
- Ambiente: laboratório pessoal

## Problema

Durante os primeiros testes do Lubuntu pelo pendrive, a placa Wi-Fi não era reconhecida corretamente.

O objetivo foi descobrir a causa antes de realizar a instalação definitiva do sistema.

## Investigação

Durante o diagnóstico, foi identificado que o notebook estava utilizando **Secure Boot** habilitado.

Também foi observado um erro relacionado ao carregamento do driver:

`Key was rejected by service`

Esse comportamento indicava que o firmware poderia estar impedindo o carregamento do módulo necessário para o funcionamento do Wi-Fi.

## Solução

A configuração de firmware UEFI foi acessada pelo menu de inicialização do notebook.

Na seção de segurança, o:

`Secure Boot: Enabled`

foi alterado para:

`Secure Boot: Disabled`

As alterações foram salvas e o Lubuntu foi iniciado novamente pelo pendrive.

## Validação

Após desativar o Secure Boot:

- Wi-Fi foi reconhecido;
- conexão com a rede funcionou normalmente;
- áudio funcionou;
- touchpad funcionou;
- o sistema iniciou normalmente.

Com os testes concluídos, o Lubuntu foi instalado no notebook.

## O que aprendi

Este laboratório mostrou, na prática, a importância de investigar problemas de hardware e inicialização antes de aplicar uma solução.

Também aprendi que o Secure Boot pode interferir no carregamento de determinados módulos ou drivers no Linux e que uma mensagem de erro pode ser uma pista importante para encontrar a causa do problema.

## Próximos passos

- Configurar o ambiente Linux;
- aprofundar os estudos de redes;
- aprender administração básica do Linux;
- montar novos laboratórios de cibersegurança;
- documentar cada laboratório neste repositório.
