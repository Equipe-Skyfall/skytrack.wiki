# 🧪 Documentação de Testes Unitários

## 📌 Introdução
Os testes unitários têm como objetivo garantir a validação das funcionalidades e a rastreabilidade do comportamento do sistema. Eles asseguram que cada parte crítica do projeto funcione corretamente de forma isolada, contribuindo para maior qualidade, estabilidade e confiabilidade do código.

---

## 🔍 Unidade de Teste
Uma **unidade de teste** representa a menor parte do código capaz de ser verificada individualmente.  
Neste projeto, as unidades avaliadas incluem:

- Funções  
- Comportamentos de entrada e saída  
- Pequenos componentes independentes  

Essa abordagem permite validar cada parte isoladamente, garantindo precisão e segurança.

---

## 🛠 Ferramentas
O projeto utiliza o **Jest** como framework principal de testes unitários.

- Os testes utilizam dados **mockados**, simulando comportamentos reais.  
- O uso de mocks evita acesso a recursos externos e garante que o projeto não seja afetado durante a execução dos testes.

---

## ▶️ Execução dos Testes

### **1. Instalação das dependências**
```bash
npm install
```

### **2. Execução dos testes**
```bash
npm test
```

O Jest realiza automaticamente a execução dos testes, validação das asserções e geração dos relatórios necessários.

---

## 🔄 Fluxo de Desenvolvimento

1. O desenvolvedor cria o arquivo de teste referente à sua tarefa.  
2. Os testes são executados e validados localmente.  
3. O código é enviado ao GitHub.  
4. É aberto um Pull Request para a branch **dev**.  
5. O GitHub Actions executa os testes automatizados.  
6. Após aprovação, abre-se um novo Pull Request para a branch **test**, iniciando a etapa de testes de integração.

---

## 📂 Por Onde Começar
Os arquivos de teste estão localizados nas pastas:

- `tests/`  
- `__tests__/`  

O projeto também inclui um arquivo de exemplo para orientar novos desenvolvedores, garantindo consistência na implementação dos testes.

---

## ✔️ Conclusão
Este documento fornece uma visão clara do funcionamento, ferramentas e fluxo de testes unitários no projeto, permitindo que novos colaboradores entendam rapidamente como criar, executar e manter os testes.

