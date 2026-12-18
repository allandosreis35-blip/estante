# Minha estante

Catálogo pessoal de livros, HQs e mangás. O site fica no GitHub Pages e os dados ficam no Firebase (Firestore), com login pelo Google.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O catálogo inteiro (HTML, CSS e JavaScript) |
| `firebase-config.js` | A configuração do seu projeto Firebase |
| `firestore.rules` | As regras de segurança: cada pessoa só acessa a própria estante |

## 1. Firebase

1. Em https://console.firebase.google.com, crie um projeto (o Google Analytics é opcional).
2. **Firestore Database** → *Criar banco de dados* → modo de produção, região `southamerica-east1` (São Paulo).
3. Na aba **Regras** do Firestore, apague o que estiver lá, cole o conteúdo de `firestore.rules` e clique em *Publicar*.
4. **Authentication** → *Vamos começar* → *Sign-in method* → ative **Google**.
5. **Configurações do projeto** (engrenagem) → *Seus apps* → ícone `</>` (Web) → registre o app (sem marcar Hosting) → copie o objeto `firebaseConfig` para dentro de `firebase-config.js`.

## 2. GitHub Pages

1. Crie um repositório (por exemplo, `estante`) e envie os três arquivos para a raiz.
2. **Settings** → **Pages** → *Source: Deploy from a branch* → branch `main`, pasta `/ (root)` → *Save*.
3. Em um ou dois minutos o site fica em `https://SEU-USUARIO.github.io/estante/`.

## 3. Liberar o domínio no login

No Firebase: **Authentication** → **Settings** → **Authorized domains** → *Add domain* → `SEU-USUARIO.github.io`.

Pronto: abra o site, clique em **Entrar com Google**, e o que você cadastrar fica disponível em qualquer aparelho em que você entrar com a mesma conta. Sem conexão, o app mostra a última cópia salva no aparelho e sincroniza quando a conexão voltar.

## Backup

O botão **Copiar backup** copia toda a estante em JSON. **Importar JSON** traz um backup de volta, e também serve para passar para a nuvem o que você cadastrou na versão do Claude.
