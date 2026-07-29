# sysdrive-legal

Site estático dedicado (sem build/Node) servido no subdomínio **`legal.sysdrive.com.br`**.
Serve de **página inicial do aplicativo** para a verificação OAuth do Google e concentra as
informações de permissão do app + política de privacidade, sem poluir o site de marketing
(`sysdrive-home`).

Páginas:

- `index.html` — descrição do app "Sysdrive", integração com a conta Google e escopos solicitados.
- `politica-de-privacidade.html` — Política de Privacidade (LGPD + uso de dados do Google).
- `styles.css`, `assets/sysdrive-mark.png` — estilo e logo.

> Se quiser outro rótulo de subdomínio (ex.: `sobre.` ou `info.`), troque `legal.` em todos os
> lugares. **Não** use `app.sysdrive.com.br` — esse já é o frontend do sistema.

---

## 1. DNS

Aponte o subdomínio para o mesmo servidor do site principal:

```
legal.sysdrive.com.br.   A   <IP_DO_SERVIDOR>
```

(ou um `CNAME` para `sysdrive.com.br`, conforme seu provedor).

## 2. Deploy dos arquivos

```bash
# a partir da raiz do monorepo, no seu computador
rsync -av ./sysdrive-legal/ root@<IP_DO_SERVIDOR>:/var/www/sysdrive-legal/
```

(Não há passo de build — os arquivos já são estáticos e prontos para servir.)

## 3. VirtualHost Apache

```apache
# /etc/apache2/sites-available/legal.sysdrive.com.br.conf
<VirtualHost *:80>
    ServerName legal.sysdrive.com.br
    DocumentRoot /var/www/sysdrive-legal

    <Directory /var/www/sysdrive-legal>
        Options -Indexes
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

```bash
a2ensite legal.sysdrive.com.br
apache2ctl configtest
systemctl reload apache2

# HTTPS (certificado gratuito Let's Encrypt)
certbot --apache -d legal.sysdrive.com.br
```

## 4. Verificação de propriedade no Google

O site principal foi verificado por **URL-prefix** (arquivo `googlecb4aed5f3e781166.html`),
que **não cobre subdomínios**. Escolha uma das opções:

- **Recomendado:** no Google Search Console, adicione uma **propriedade de Domínio**
  (`sysdrive.com.br`) via registro **DNS TXT**. Isso cobre `sysdrive.com.br` e todos os
  subdomínios de uma vez, incluindo `legal.sysdrive.com.br`.
- **Alternativa:** adicione `legal.sysdrive.com.br` como propriedade URL-prefix e faça o upload
  do arquivo de verificação HTML que o Search Console gerar, na raiz deste site.

## 5. Configuração da tela de consentimento OAuth (Google Cloud Console)

Em **APIs e serviços → Tela de consentimento OAuth**, ajuste — conferindo caractere por caractere:

| Campo | Valor |
|---|---|
| Nome do app | `Sysdrive` |
| Página inicial do aplicativo | `https://legal.sysdrive.com.br` |
| Link da Política de Privacidade | `https://legal.sysdrive.com.br/politica-de-privacidade.html` |
| Domínios autorizados | `sysdrive.com.br` |

## 6. Reenviar a verificação

O Google **não** re-verifica sozinho — o painel mostra o resultado da última análise.
Depois de publicar e ajustar os campos acima, **reenvie a verificação** na tela de consentimento.

> Lembrete: `gmail.send` é um escopo **restrito**. Após passar nos checks de marca/homepage, a
> verificação ainda exigirá um **vídeo de demonstração** do fluxo de OAuth e, possivelmente, uma
> avaliação de segurança **CASA**.
