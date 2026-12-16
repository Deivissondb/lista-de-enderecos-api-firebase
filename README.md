# Lista de Endereços

Aplicativo Flutter para cadastro e gerenciamento de endereços, com busca de CEP por API, persistência no Firebase e operações de criação, edição, listagem e exclusão.

## Funcionalidades

- Listagem de endereços cadastrados
- Cadastro de novo endereço
- Edição de endereço existente
- Exclusão de registros
- Busca automática de dados a partir do CEP
- Componentes reutilizáveis de formulário e cartões
- Persistência com Cloud Firestore

## Tecnologias

- Flutter e Dart
- Firebase Core, Cloud Firestore e Firebase Storage
- GetX para estado e navegação
- HTTP e HTTP Interceptor
- Font Awesome Flutter

## Estrutura

```text
lib/src/
  components/
  controllers/
  models/
  services/
  views/
```

## Como executar

Pré-requisitos: Flutter instalado e Firebase configurado para a plataforma desejada.

```bash
flutter pub get
flutter run
```

## Objetivo

Projeto de estudo focado em consumo de API, formulários, CRUD e integração do Flutter com serviços do Firebase.
