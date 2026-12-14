# Projeto-DIO-sobre-ataques-

Desafio DIO - Estudo sobre Ransomware, Keylogger e Defesa

Esse repositório é para a entrega do desafio de cibersegurança da DIO. Como o desafio permite focar na documentação e no estudo das ameaças, organizei aqui minhas anotações sobre como funcionam dois tipos bem comuns de malware (Ransomware e Keylogger) e, principalmente, o que fazer para proteger sistemas e usuários contra eles.

Como essas ameaças funcionam na teoria

Ransomware

O ransomware é um tipo de código malicioso focado em sequestrar dados. Na prática, ele varre pastas específicas do sistema e usa algoritmos de criptografia (geralmente combinando criptografia simétrica para travar os arquivos rápido e assimétrica para proteger a chave) deixando tudo inacessível. Depois disso, ele deixa um aviso na tela pedindo pagamento para liberar a chave de descriptografia.

Keylogger

Já o keylogger atua de forma silenciosa capturando tudo o que a pessoa digita no teclado. Ele fica escutando os eventos do sistema operacional e salva essas teclas em algum arquivo de texto escondido, para depois enviar essas informações para fora (como senhas de banco, e-mails e logins corporativos) sem que o usuário perceba nada diferente no computador.

Como se proteger e evitar esse tipo de ataque

Analisando como eles agem, dá para ver que a proteção depende tanto de ferramentas técnicas quanto de cuidado no dia a dia:

Backups frequentes e isolados: Contra ransomware, a defesa principal é ter cópias de segurança fora da rede principal (regra 3-2-1). Se os arquivos forem travados, dá para restaurar tudo sem precisar ceder ao resgate.

Antivírus e EDR atualizados: Ferramentas modernas não olham só a assinatura do arquivo, mas também o comportamento (por exemplo, bloqueando um programa estranho que começa a alterar centenas de arquivos ou monitorar o teclado de repente).

Sandboxing: Testar arquivos suspeitos ou desconhecidos em ambientes isolados antes de abrir na máquina principal.

Privilégio mínimo: Não usar a conta de administrador no dia a dia. Se um malware rodar em uma conta comum, o estrago que ele consegue fazer no sistema é bem menor.

Conscientização (Phishing): A maioria dessas infecções começa com alguém clicando em um anexo falso de e-mail ou baixando programa pirata. Desconfiar de links e usar autenticação em dois fatores (MFA) ajuda a barrar tanto o acesso inicial quanto o uso de senhas roubadas por keyloggers.

Conclusão

Estudar a lógica por trás desses ataques mostra que a segurança não depende de uma solução única. Combinar backups bem feitos, restrição de permissões no sistema e atenção contra engenharia social já corta a maior parte dos riscos no mundo real.
