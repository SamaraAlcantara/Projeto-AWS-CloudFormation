# AWS CloudFormation

## 📌 Introdução
O **AWS CloudFormation** é um serviço que auxilia na **automação da criação e gerenciamento de recursos AWS** por meio de **templates** escritos em **JSON** ou **YAML**.  
Com ele, é possível provisionar e simplificar o gerenciamento da infraestrutura, ainda permite a replicação e vervionamentodos recursos.  

🔗 [Documentação oficial](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)

---

## 🗂️ Templates
Os **templates** são na linguagem JSON ou YAML.  

Exemplo visual de um template:  
![templates exemplo](https://github.com/user-attachments/assets/9b209315-e0e2-42cc-9678-188a8e7477e5)

---

## 🚀 Criando uma Stack
Uma **stack** (ou pilha) é a instância de um template em execução, que cria e gerencia recursos AWS conforme definido.  

**Passos para criar uma stack:**
Pré-requisito: criar modelo de pilha.
1. Abra o console do AWS CloudFormation.  
2. Confirme a região em que está e vá em **criar pilha**.
3. Escolha entre criar com novos recursos ou importar recursos existentes.
![criar pilha](https://github.com/user-attachments/assets/4a885ccb-7b3a-4286-8ce3-8a6c1263fc88)
4. Siga o passo a passo de configuração conforme cada modelo escolhido.     
   - Importação de recursos:
   ![stack com importação de recursos](https://github.com/user-attachments/assets/360715da-23f0-40b9-83fe-2efdd5ae68f9)
   ![stack com importação de recursos2](https://github.com/user-attachments/assets/7c061922-371f-4039-9fe5-4490f144e05a)
 
5. Por fim, executar a criação da stack.  

