# Aplicativo de Troca de Turno

Um aplicativo mobile profissional para controle de equipamentos industriais e troca de turnos entre operadores.

## 🚀 Funcionalidades

### Sistema de Autenticação
- Login com dois tipos de usuário (Turno 1 e Turno 2)
- Interface moderna e profissional
- Validação de credenciais

### Gestão de Equipamentos
O aplicativo gerencia equipamentos organizados por categorias:

#### Secagem
- Evaporador 1
- Evaporador 2

#### Cristalização
- Cristalizador Principal

#### Fracionado
- Fracionador

#### Máquinas
- Máquina Fast
- Máquina VS300
- Máquina Bosch

#### Pasteurização
- Pasteurização Parte 1
- Pasteurização Parte 2

#### Pasteurização de Creme
- Pasteurizador de Creme

#### Estocagem
- Sistema de Estocagem

#### Recepção
- Área de Recepção

#### Mistura
- Misturador Principal

#### Central CIP
- Central CIP N3

### Troca de Turno
- Seleção de equipamento
- Registro de status do equipamento (Operacional, Manutenção, Parado, Problema)
- Observações detalhadas
- Histórico de trocas
- Validação de dados

## 🛠️ Tecnologias Utilizadas

- **Android**: Kotlin
- **Arquitetura**: MVVM (Model-View-ViewModel)
- **Injeção de Dependência**: Hilt
- **Banco de Dados**: Room
- **UI**: Material Design 3
- **Navegação**: Navigation Component
- **Coroutines**: Para operações assíncronas

## 📱 Estrutura do Projeto

```
app/
├── src/main/java/com/seu/nome/trocadeturno/
│   ├── data/
│   │   ├── model/          # Modelos de dados
│   │   ├── dao/            # Data Access Objects
│   │   ├── database/       # Configuração do Room
│   │   ├── repository/     # Repositórios
│   │   └── initializer/    # Inicialização de dados
│   ├── ui/
│   │   ├── auth/           # Tela de login
│   │   ├── main/           # Tela principal
│   │   ├── equipment/      # Gestão de equipamentos
│   │   ├── handover/       # Troca de turno
│   │   └── adapter/        # Adapters do RecyclerView
│   ├── di/                 # Módulos de injeção de dependência
│   └── TrocaDeTurnoApplication.kt
└── src/main/res/
    ├── layout/             # Layouts das telas
    ├── drawable/           # Ícones e recursos gráficos
    ├── values/             # Cores, strings, temas
    └── ...
```

## 🔧 Configuração e Instalação

### Pré-requisitos
- Android Studio Arctic Fox ou superior
- Android SDK 24+
- Kotlin 1.8+

### Instalação
1. Clone o repositório
2. Abra o projeto no Android Studio
3. Sincronize as dependências do Gradle
4. Execute o aplicativo

### Usuários Padrão
- **Turno 1**: usuário: `turno1`, senha: `123456`
- **Turno 2**: usuário: `turno2`, senha: `123456`

## 📋 Como Usar

### 1. Login
- Abra o aplicativo
- Use as credenciais do seu turno
- Ou clique nos botões de acesso rápido

### 2. Navegação
- Na tela principal, visualize as categorias de equipamentos
- Toque em uma categoria para ver os equipamentos
- Toque em um equipamento para ver detalhes

### 3. Troca de Turno
- Toque no botão flutuante "Troca de Turno"
- Selecione o equipamento
- Defina o status atual
- Adicione observações
- Complete a troca

## 🎨 Design

O aplicativo segue os princípios do Material Design 3 com:
- Cores profissionais (azul, laranja, verde)
- Interface limpa e intuitiva
- Navegação consistente
- Feedback visual adequado
- Responsividade para diferentes tamanhos de tela

## 🔒 Segurança

- Validação de dados de entrada
- Tratamento de erros robusto
- Persistência segura de dados
- Controle de acesso por turno

## 📊 Banco de Dados

O aplicativo utiliza Room Database com as seguintes entidades:
- **User**: Usuários do sistema
- **Equipment**: Equipamentos industriais
- **ShiftHandover**: Registros de troca de turno

## 🚀 Funcionalidades Futuras

- [ ] Relatórios de troca de turno
- [ ] Notificações push
- [ ] Sincronização em nuvem
- [ ] Dashboard de métricas
- [ ] Integração com sensores IoT
- [ ] Modo offline

## 📝 Licença

Este projeto é proprietário e destinado ao uso interno da empresa.

## 👥 Suporte

Para suporte técnico ou dúvidas sobre o aplicativo, entre em contato com a equipe de desenvolvimento.

---

**Desenvolvido com ❤️ para controle industrial profissional**
