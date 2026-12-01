[![arckhe-klingaimcp — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-klingaimcp/guia/index.html)

# klingaimcp

Integração do **Kling AI** (MCP + CLI) no pipeline de geração automática de imagens e vídeos.

- **[GUIA-KLING-MCP-CLI.md](GUIA-KLING-MCP-CLI.md)** — guia completo: instalação (MCP e CLI), comandos, modelos disponíveis, limites/créditos e o fluxo de automação "imagens → cenas animadas → vídeo final".

## Resumo rápido

```bash
npm i -g @klingai/cli-global@latest   # 0.2.1: --model obrigatório
kling login                       # OAuth via browser
kling who_am_i                    # modelos e parâmetros
kling text_to_image --model kling-image-v3_0 "..." --poll
kling image_to_video --image cena.png --model kling-video-v3_0_turbo "..." --poll
```

**Kling 4.0** (até 30 s, 10 quadros-chave) está em preview e chega conta por conta — ver o guia.

URLs de resultado expiram em 24h — baixar na hora. Fala em idioma não-inglês: prompt inteiro no idioma alvo; para voz própria, dublagem por cima com ffmpeg (ver guia — o MCP/CLI não aceita áudio de entrada).
