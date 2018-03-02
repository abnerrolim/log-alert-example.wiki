> O texto abaixo é um resumo traduzido [deste artigo](https://www.javacodegeeks.com/2011/01/10-tips-proper-application-logging.html) do Java Code Geeks + insights próprios e é somente uma listagem de práticas, para o conteúdo completo e uma explicação detalhada, leia o artigo original.

### 1. Aprenda usar corretamente sua lib de log.
Aprenda como logar devidamente utilizando os recursos da API.
**Exemplo (SLF4J)**
Use isso
```java
log.debug("Encontrado {} registros com o filtro {}", qtd, filter);
```
Ao invés disso
```java
log.debug("Encontrado " +  qtd  + " registros com o filtro " + filter);
```
**Motivo:** Além de ser mais fácil de ler, o template {} do SLF4J tem melhorias, não usa concatenação para formar a mensagem e evita também uma chamada toString() caso o nível de log esteja sendo filtrado. Uma App com nível WARN, por exemplo, chamaria toString de qualquer forma no primeiro exemplo.

Outro exemplo é criar um padrão de string nos logs para que logs do mesmo nível sejam diferenciados. Por exemplo, ERRO FATAL e ERRO no SLF4J serão logados no nível error. Não há SEVERE, FATAL entre outros levels, porquê semanticamente são considerados erros. O SLF4J permite o uso de Markers (que esse projeto o faz), para adicionar uma classificação entre mensagens de mesmo nível. Esse conceito é integrado com addapters, filters, e outras funcionalidades, facilitando casos específicos de implementação.
> SLF4J é somente um facade para api de logs. Markers são suportados apenas pelo logback e l4j2 atualmente.

### 2. Use os levels de log
ERROR – Erros que não podem ser tolerados e devem ser investigados imediatamente. Uma aplicação não deve apresentar ERROR em produção, por exemplo.
WARN – O processo pode continuar, mas é preciso informar pois é possível que não seja o fluxo desejado e, de preferência, sugerindo potênciais problemas. Pode ser tolerado pela aplicação, mas é preciso que alguém tenha ciência para que verifique e justifique.
Ex:
* dados não disponíveis, usando valores de cache
* Aplicação rodando em modo de desenvolvimento, módulo de auto-scaling desativado
* Administrador com o password default, possível falha de segurança.
INFO – Algo importante finalizou e administradores ou usuários avançados deveriam ser informados disso. Aplicado ao início e fim de grandes tarefas, como migração de banco, etc.
DEBUG – Muito útil para desenvolvedores. Tem um tópico para DEBUG mais a frente.
TRACE – Informação muito detalhada, direcionada somente para desenvolvimento. Tipicamente no início do desenovolvimento será logado cada ação e valores que descrevam o contexto, porém depois de um tempo, provávelmente este nível estará sempre desabilitado.

### 3. Conheça o que está sendo logado
 Evite NullPointerException's
```java
log.info("Processando requeste com id {}", request.getId());
```
Tem absoluta certeza que o request nunca será null?
Outro problema pode ser com collections (ou objeto com collections)
```java
log.info("Retornando usuários {}", users);
```
Se chamado (INFO ativo), o toString pode causar todo tipo de erros: OutOfMemory, N+1 select, thread starvation (log é síncrono), Lazy instantiation, arquivo de log cheio...
Dessa forma o ideal seria logar somente o ID da entidade (veja no artigo abordagens para isso)

Conhecer o que vai ser logado é ter uma boa implementação toString. Use o lombok ou outra lib, evite de acrescentar dados sensíveis, etc.

### 4. Evite efeitos colaterais
O log deve ter pouco ou nenhum impacto no comportamento da aplicação. No tópico anterior, listou-se alguns dos possíveis erros que um simples toString pode causar. Evite-os. Outro efeito colateral é sobre a performance, log de objetos gigantes desnecessariamente ou com o nível incorreto (INFO ao invés de DEBUG), chamadas ao toString desnecessárias, etc.

### 5. Seja descritivo e conciso
* Evite mensagens genéricas do tipo "Valor inválido", "Mensagem processada", informe pelo menos o que passou (qual id, objeto, quais parâmetros do método, etc). Logs são usados em sua maioria para identificar problemas/auditorias, insira o contexto.
* Evite criar códigos secretos que você e sua equipe possam traduzir. Por exemplo, quando houver no log #@$#%QS--, significa que o método X foi executado com permissão de administrador. Os logs serão usados por qualquer um e também pode servir como documentação complementar, então evite.
* Não logue informações "secretas" ou pessoais.

### 6. Tune o pattern usado
Observe o que está sendo configurado no seu log quanto ao pattern para log
```xml
<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
        <pattern>%d{HH:mm:ss.SSS} %-5level [%thread][%logger{0}] %m%n</pattern>
    </encoder>
</appender>
```
Configure algo mínimo e informativo


