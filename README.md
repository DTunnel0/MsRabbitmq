# MsRabbitmq

## Topologia

O broker sobe com bootstrap explícito:

- [bootstrap.sh](/home/dutra/DTunnel/MsRabbitmq/bootstrap.sh)
- [rabbitmq.conf](/home/dutra/DTunnel/MsRabbitmq/rabbitmq.conf)
- [definitions.json](/home/dutra/DTunnel/MsRabbitmq/definitions.json)

No boot ele:

- inicia o broker
- importa `definitions.json`
- reaplica o usuário admin definido por `RABBITMQ_DEFAULT_USER` e `RABBITMQ_DEFAULT_PASS`
- reaplica as permissões do admin em `/`

Isso evita o caso de volume antigo com senha divergente e também cria:

- exchanges `dtunnel.events`, `dtunnel.retry`, `dtunnel.requeue`, `dtunnel.dlq`
- filas principais, retry e DLQ de todos os consumidores atuais
- remoção explícita das filas obsoletas listadas em `obsolete-queues.txt`

O `MsDevice` nao usa mais RabbitMQ para `update_last_seen`; esse fluxo foi movido para Redis.

## Projeção do acesso iOS

O acesso iOS não cria exchange, routing key ou fila específica. A capacidade
`ios.access`, calculada pelo `MsUser`, viaja no contrato aditivo já existente de
`user.updated` e nos snapshots `user.synchronized.v1`. Recursos compartilhados
continuam usando `member.resources.changed.v1`.

Os consumidores relevantes são `ms_config`, `ms_app_config` e `ms_text`, cada
um com suas filas principal, retry e DLQ já declaradas em `definitions.json`.
Antes de desligar a gratuidade ou liberar o cliente iOS, confira que os três
serviços consumiram a mesma geração de projeção. Não adicione uma fila
`ios.access`: isso duplicaria a fonte de verdade e criaria uma ordem concorrente
com os eventos de usuário.

As filas dos serviços Python usam uma fila `.retry` com expiração por mensagem.
O `MsVPS` usa filas de retry por atraso (`.retry.5000` até `.retry.60000`),
exatamente como o adapter do serviço declara em runtime.

O broker registra warnings e erros. Conexões e canais abertos normalmente não
geram logs informativos, evitando volume excessivo em consumidores frequentes.

## Deploy

Docker Compose:

```bash
docker compose up -d
```

Docker Swarm:

```bash
docker stack deploy -c docker-stack.yml ms_rabbitmq
```

## Validação

Depois de subir, confira:

```bash
docker exec rabbitmq rabbitmqctl list_exchanges name type
docker exec rabbitmq rabbitmqctl list_queues name
docker exec rabbitmq rabbitmqctl list_bindings
```

Depois de alterar consumidores ou routing keys, atualize a fonte executável:

```bash
python3 update_topology.py
```
