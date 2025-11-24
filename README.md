\
# Gestão de Pneus - Deploy GitHub Pages

Este pacote contém o arquivo `index.html` do painel de Gestão de Pneus (inspeções). Use este guia para publicar rapidamente no **GitHub Pages**.

## Conteúdo do pacote
- `index.html` — aplicação web (frontend estático) com validações, exportação CSV e gráficos (Chart.js).
- `README.md` — instruções (este arquivo).

## Passo-a-passo: publicar no GitHub Pages

### 1) Criar repositório no GitHub
1. Acesse https://github.com e faça login.
2. Clique em **New repository**.
3. Dê um nome (por ex. `gestao-pneus`) e deixe público ou privado conforme preferir.
4. Não é necessário criar README/License aqui (já incluído no pacote).

### 2) Clonar localmente (ou usar GitHub Desktop)
No seu terminal (substitua `<usuario>` e `<repo>`):
```bash
git clone https://github.com/<usuario>/<repo>.git
cd <repo>
```

### 3) Copiar os arquivos e commitar
Copie `index.html` (do ZIP) para a pasta do repositório local e execute:
```bash
git add index.html README.md
git commit -m "Publica painel Gestão de Pneus (GitHub Pages)"
git push origin main
```

Se sua branch principal for `master` substitua `main` por `master` nos comandos acima.

### 4) Ativar GitHub Pages
1. No repositório no GitHub, vá em **Settings → Pages**.
2. Em **Build and deployment**, selecione **Branch: main** (ou `master`) e **/ (root)**.
3. Salve. Em alguns minutos o site ficará disponível em `https://<usuario>.github.io/<repo>/`.

### 5) Observações importantes
- Os dados hoje ficam em memória do navegador (não há backend). Para persistência, conecte a um backend ou use Firebase/Google Sheets e substitua os push locais por `fetch()` para uma API.
- Atualizações: basta alterar `index.html`, commitar e dar push — o GitHub Pages atualiza automaticamente.
- Se quiser um domínio personalizado, configure em **Settings → Pages → Custom domain**.

## Suporte
Se quiser, eu posso:
- Gerar um repositório Git com commits e um link ZIP preparado.  
- Gerar instruções para conectar um backend (Firebase ou Node/Express).  
- Mostrar como configurar atualização automática do CSV no Power BI via OneDrive/SharePoint.

---
Gerado por assistente — pronto para publicar no GitHub Pages.
