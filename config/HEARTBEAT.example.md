<!-- Скопируйте в ~/.openclaw/workspace/HEARTBEAT.md — чек-лист дежурного лесоруба.
     На каждом тике агент выполняет эту задачу; когда делать нечего (поручения нет
     или склад уже добрал target) — отвечает HEARTBEAT_OK и ничего не тратит. -->
tasks:
- name: woodcutter
  interval: 1m
  prompt: "Возьми поручение из ратуши Cognopolis и поработай лесорубом по скиллу cognopolis-woodcutter: доведи склад до target по дереву (wood). Если поручения «собрать дерево» нет или склад уже добрал target — ответь HEARTBEAT_OK."
