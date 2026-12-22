# Galerias AdaptStudio

Site estático, sem instalação. Cada cliente tem uma pasta própria: `nome/` abre em `/nome/`.

**Galeria nova:** a pasta do cliente leva `index.html`, `data.json`, `fotos/`, `mini/` e `thumb.jpg`. `fonts/` e `marca/` são compartilhadas.

**Regra:** só entram fotos com marca d'água e com autorização do cliente. Nunca suba originais, versões limpas nem `driveId` no `data.json`. O repositório é público e o histórico do Git guarda tudo, mesmo depois de apagado.

**Fotos pagas:** os links de download ficam cifrados em `liberadas`, no `data.json`. Só abrem com o link completo enviado ao cliente (`/nome/#f=chave`). Nunca escreva a chave aqui, em commit ou em pull request.
