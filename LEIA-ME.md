# TimeTrack PWA — Instruções de instalação

## O que é uma PWA?
Uma PWA (Progressive Web App) é um site que funciona como um app nativo no telemóvel.
Não precisas de publicar na App Store nem no Google Play.

---

## Como instalar no telemóvel

### iPhone (Safari)
1. Abre o site no Safari
2. Toca no botão de **Partilhar** (ícone de caixa com seta para cima)
3. Desliza para baixo e toca em **"Adicionar ao ecrã de início"**
4. Confirma tocando em **"Adicionar"**
5. O app aparece no ecrã inicial como um app normal!

### Android (Chrome)
1. Abre o site no Chrome
2. Aparece automaticamente um banner na parte inferior "Instalar TimeTrack"
3. Toca em **"Instalar"**
4. Ou: toca nos 3 pontos (⋮) no canto superior direito → "Instalar app"

---

## Como colocar o site online (gratuito)

### Opção 1 — Netlify (mais fácil, recomendado)
1. Vai a **netlify.com** e cria uma conta gratuita
2. Arrasta a pasta `timetrack-pwa` para o browser no painel do Netlify
3. O site fica online em segundos com um URL como `timetrack-xxxx.netlify.app`
4. Partilha o link com o telemóvel e instala!

### Opção 2 — GitHub Pages (gratuito)
1. Cria uma conta em **github.com**
2. Cria um novo repositório público
3. Faz upload dos ficheiros da pasta `timetrack-pwa`
4. Vai em Settings → Pages → Source: main branch
5. O site fica em `seutilizador.github.io/timetrack`

### Opção 3 — Vercel (gratuito)
1. Vai a **vercel.com** e cria uma conta
2. Clica em "Add New Project" → "Deploy from template"
3. Ou arrasta a pasta diretamente

---

## Ficheiros incluídos
```
timetrack-pwa/
├── index.html      ← App completo (HTML + CSS + JS)
├── manifest.json   ← Configuração PWA (nome, ícone, cores)
├── sw.js           ← Service Worker (funciona offline)
└── icons/
    ├── icon-72.png
    ├── icon-96.png
    ├── icon-128.png
    ├── icon-152.png
    ├── icon-180.png
    ├── icon-192.png
    └── icon-512.png
```

## Funcionalidades
- Registo de horas com data, horário início/fim, taxa hora
- Gestão de clientes com cores personalizadas
- Relatórios com gráficos por período e por cliente
- Exportação CSV (Excel)
- Idiomas: Português, English, Español, Français
- Moedas: €, R$, $
- Funciona offline após primeira visita
- Dados guardados localmente no dispositivo
- Suporte a modo claro e escuro automático
