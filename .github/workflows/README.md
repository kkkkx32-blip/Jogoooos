# Level Baby — app Android nativo (Kotlin)

Sem HTML e sem WebView: o jogo foi reescrito em Kotlin e desenhado com Canvas nativo
(SurfaceView, 60 FPS fixos), com áudio sintetizado (AudioTrack), toque multitoque e
progresso salvo em SharedPreferences. As 8 fases estão em `app/src/main/res/raw/levels.json`.

## Recursos
- Vibração curta ao pular e forte ao morrer (liga/desliga em Ajustes).
- Música de fundo sintetizada, com botão de mudo separado dos efeitos (ícones no topo).
- Ajustes (engrenagem): tamanho dos botões, vibração e "Mover os botões na tela" (arraste e toque em Pronto). Tudo fica salvo.
- Tela de "Fase concluída" com mortes e tempo da fase.

## Gerar o APK de teste
1. Suba tudo num repositório no GitHub (inclusive `.github`).
2. **Actions > Build Level Baby > Run workflow** e baixe `LevelBaby` em Artifacts.

## Versão assinada + .aab (Play Store)
Gere a chave UMA vez e guarde arquivo e senhas (sem ela você não atualiza o app):

    keytool -genkeypair -v -keystore levelbaby.keystore -alias levelbaby \
      -keyalg RSA -keysize 2048 -validity 10000
    base64 -w0 levelbaby.keystore     # Mac: base64 -i levelbaby.keystore

GitHub > Settings > Secrets and variables > Actions: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`.
Com os 3 secrets o build gera APK assinado + `.aab`.

## Publicar na Play Store
- Conta de desenvolvedor Google Play e verificação de identidade.
- Política de privacidade: ative GitHub Pages na pasta `/docs`, troque SEU-EMAIL-AQUI em `docs/privacy.html`.
- Imagens em `store/` (ícone 512, gráfico 1024x500). Faltam capturas de tela, tire no celular em paisagem.
- Preencha classificação indicativa e segurança dos dados (o jogo não coleta nada).
- Contas pessoais novas: teste fechado com 12 testadores por 14 dias seguidos antes da produção.
- O app mira o Android 16 (API 36), exigido pela Play para apps novos.
