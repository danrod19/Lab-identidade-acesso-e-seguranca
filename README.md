# Lab-identidade-acesso-e-seguranca
Este repositório contém o resumo das lições aprendidas durante o desenvolvimento do lab na DIO

1. Microsoft Entra ID (antigo Azure Active Directory)

Serviço de identidade na nuvem que autentica usuários e gerencia acessos.
Permite:

Login único (SSO) para apps e serviços.
Autenticação multifator (MFA).
Integração com diretórios locais via Azure AD Connect.


Recursos:

Grupos e funções para controle de acesso.
Identidades externas para parceiros e clientes.




2. Autenticação e Autorização

Autenticação: Verifica a identidade do usuário (ex: senha, biometria, MFA).
Autorização: Define o que o usuário pode acessar ou fazer.
Ferramentas:

Azure Role-Based Access Control (RBAC): Permite atribuir permissões com base em funções (ex: Leitor, Contribuidor).
Azure Resource Manager (ARM): Gerencia recursos e políticas de acesso.




3. Acesso Condicional

Permite aplicar políticas dinâmicas de acesso com base em:

Localização do usuário.
Dispositivo usado.
Risco de login.


Exemplo: bloquear acesso de dispositivos não gerenciados ou exigir MFA fora da rede corporativa.
Configurado via Microsoft Entra ID.


4. Segurança de Rede

Proteção dos recursos contra acessos indevidos:

Network Security Groups (NSG): Controlam o tráfego de rede por regras.
Azure Firewall: Firewall gerenciado para filtrar tráfego.
Azure DDoS Protection: Protege contra ataques de negação de serviço.




5. Proteção de Dados e Monitoramento

Azure Defender (Microsoft Defender for Cloud):

Avalia a postura de segurança.
Detecta ameaças em VMs, bancos de dados, containers, etc.


Microsoft Sentinel:

SIEM/SOAR nativo na nuvem.
Coleta e analisa logs para detectar e responder a incidentes.


Azure Key Vault:

Armazena segredos, chaves e certificados com segurança.




6. Princípios de Segurança no Azure

Zero Trust:

Nunca confiar automaticamente.
Verificar explicitamente cada acesso.
Aplicar políticas de menor privilégio.


Segurança por design:

Criação de soluções com segurança integrada desde o início.




