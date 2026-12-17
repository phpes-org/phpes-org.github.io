---
title: "Atualize seu PHP: novas versões corrigem 15 vulnerabilidades, 5 delas críticas"
author:
    name: Rogério Lino
    link: https://github.com/rogeriolino
tags:
    - php
    - security
---

A equipe do PHP lançou hoje (17 de dezembro) as versões **8.2.37, 8.3.38, 8.4.29, 8.5.14 e 8.6.1**. São versões de segurança que corrigem 15 vulnerabilidades: 5 críticas, 3 altas e 7 médias. As 15 afetam todas as versões suportadas do PHP.

O lançamento foi [avisado na véspera](https://www.php.net/archive/2026.php#2026-12-16-1), com uma ressalva importante: as falhas críticas exigem configuração fora do padrão ou ambientes incomuns. Ainda assim, a recomendação é atualizar o quanto antes.

### As falhas críticas

#### mod_php: uso de memória já liberada em redirecionamentos internos

[CVE-2026-151113](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q). Afeta o PHP rodando como módulo do Apache. O ataque demonstrado usa uma requisição multipart malformada em servidores com um `ErrorDocument 400` local processado pelo PHP, sem precisar de autenticação.

Uma única requisição pode derrubar o worker. A execução de comandos foi demonstrada com endereços de memória conhecidos, e o advisory considera viável um exploit remoto completo.

**Até atualizar:** use as respostas de erro do próprio Apache. Isso cobre os casos demonstrados, mas não todos os redirecionamentos internos possíveis:

```apache
ErrorDocument 400 default
ErrorDocument 500 default
```

#### mod_php: corrupção de memória após um include abortado

[CVE-2026-150630](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r). Afeta aplicações que incluem scripts PHP com `virtual()` ou SSI enquanto outro script PHP está em execução. Se o script incluído é abortado, o principal continua rodando com a memória em estado inválido, o que pode levar a vazamento de dados ou execução de código.

**Até atualizar:** evite esses includes. O PHP-FPM não é afetado por nenhuma das duas falhas do `mod_php`.

#### MySQL: SQL injection com o charset gb18030

[CVE-2026-151070](https://github.com/php/php-src/security/advisories/GHSA-2pc2-jj6q-5rph). Em conexões que usam `gb18030`, o driver mysqlnd pode não escapar a string corretamente. Isso atinge `mysqli_real_escape_string()`, `PDO::quote()` e também os prepared statements emulados do PDO, que são o padrão no PDO_MySQL.

Conexões com `utf8mb4` ou qualquer outro charset não são afetadas. Mas atenção: se a aplicação não define o charset, o driver adota o padrão do servidor.

**Até atualizar:** defina `utf8mb4` explicitamente na conexão. Se precisar manter o `gb18030`, desative a emulação:

```php
$pdo->setAttribute(PDO::ATTR_EMULATE_PREPARES, false);
```

#### Injeção de comandos no shell com charsets legados

[CVE-2026-128988](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp). O escape feito por `escapeshellcmd()` e pelo quinto argumento de `mail()` pode falhar quando o PHP ou o shell usa charsets como GBK, GB18030, Big5 ou Shift_JIS. Com isso, um atacante pode executar comandos com as permissões do processo PHP.

**Até atualizar:** use locale C ou UTF-8 tanto no PHP quanto no shell, e não passe dados do usuário para o quinto argumento de `mail()`.

#### JIT: corrupção de memória após o término de um processo

[CVE-2026-150691](https://github.com/php/php-src/security/advisories/GHSA-72xx-jh52-448m). Se um processo é encerrado no meio de uma compilação do JIT, ponteiros inválidos ficam na memória compartilhada e derrubam outros processos até o PHP ser reiniciado. Execução remota de código não foi demonstrada, mas é considerada possível. O JIT vem desativado por padrão.

**Até atualizar:** se você ativou o JIT, desative com `opcache.jit=disable`.

### As falhas altas

As três permitem negação de serviço:

- [CVE-2024-8928](https://github.com/php/php-src/security/advisories/GHSA-626f-5vcj-8h2p): requisições abortadas deixam arquivos temporários que podem encher o disco. Merece atenção porque atinge CGI, **PHP-FPM** e LiteSpeed, e pode ser explorada sem autenticação, antes mesmo de o código da aplicação rodar;
- [CVE-2026-150739](https://github.com/php/php-src/security/advisories/GHSA-2cjx-4p9f-p5vq): `DateTimeZone::getTransitions()` pode consumir CPU ou memória em excesso se receber timestamps vindos do usuário;
- [CVE-2026-150185](https://github.com/php/php-src/security/advisories/GHSA-m3cg-vcm6-v2vc): `escapeshellarg()` e `escapeshellcmd()` podem travar requisições em builds thread-safe (ZTS) com locales multibyte legados.

As sete falhas médias envolvem SOAP (duas), mysqlnd, OPcache, PDO Firebird, sessões em arquivos e a página de status de exemplo do PHP-FPM. Os detalhes estão no [changelog](https://www.php.net/ChangeLog-8.php).

### O que fazer

Confira a versão em uso:

```sh
php -v
```

O comando mostra a versão do CLI, que pode ser diferente da usada pelo servidor web. Atualize para a versão corrigida do seu branch:

- PHP 8.6: **8.6.1**
- PHP 8.5: **8.5.14**
- PHP 8.4: **8.4.29**
- PHP 8.3: **8.3.38**
- PHP 8.2: **8.2.37**

Depois, reinicie o PHP-FPM ou o Apache. Quem usa Docker precisa baixar a imagem atualizada e refazer o build. Em pacotes de distribuições Linux, a correção pode chegar sem mudar o número da versão, então consulte os avisos de segurança da sua distribuição.

As versões 8.1 e anteriores não recebem mais correções oficiais, e várias dessas falhas existem há muitos anos. Se você ainda usa uma delas, é hora de planejar a migração. O mesmo vale para o PHP 8.2, cujo [suporte de segurança](https://www.php.net/supported-versions.php) termina em 31 de dezembro de 2026.

Anúncio oficial: [https://www.php.net/archive/2026.php#2026-12-17-1](https://www.php.net/archive/2026.php#2026-12-17-1)

Downloads: [https://www.php.net/downloads.php](https://www.php.net/downloads.php)
