# Radar Cripto: app Android

Este é o projeto do app Android do Radar Cripto. O GitHub compila o instalador (APK) de graça, na nuvem.
Você não precisa instalar nada no computador.

## Como gerar o APK (uma vez só, uns 10 minutos)

1. Crie uma conta grátis em github.com.
2. Clique em **New repository**, dê o nome `radar-cripto` e clique em **Create repository**.
3. Na página do repositório, clique em **uploading an existing file**.
4. Descompacte o RadarCripto.zip no computador e arraste **todo o conteúdo da pasta**
   (incluindo a pasta `.github`) para a página. Clique em **Commit changes**.
   - Dica: a pasta `.github` começa com ponto e pode estar oculta. No Windows, ative
     "Itens ocultos" no menu Exibir do Explorador de Arquivos.
5. Clique na aba **Actions**. A compilação começa sozinha e leva uns 5 minutos.
6. Quando ficar verde, vá em **Releases** (lado direito da página inicial do repositório)
   e baixe o arquivo **RadarCripto.apk**. Pode baixar direto pelo celular.

## Como instalar no celular

1. Abra o RadarCripto.apk baixado.
2. O Android vai pedir para permitir "instalar apps desconhecidos" para o navegador ou arquivos. Permita.
3. Instale e abra. Na primeira vez, aceite as notificações.

## Notificações

- Com o app aberto ou em segundo plano recente, ele escaneia o mercado a cada 5 minutos
  e manda notificação quando aparece um sinal com força de 60% ou mais.
- Tocar na notificação abre o gráfico da moeda.
- O Android pausa apps fechados para economizar bateria. Para alertas 24 horas, use
  também o robô do WhatsApp (agente_cripto.py) rodando num computador ou servidor.

## Para atualizar o app depois

Substitua o arquivo `www/index.html` pela versão nova e faça o commit. O GitHub gera um APK novo.

Aviso: são apenas sinais de análise técnica, não recomendação de investimento.
