# Flutter Integration Tests - Listin App

Este repositório demonstra como implementar e executar testes de integração e E2E (end-to-end) no Flutter usando o pacote `integration_test`. Desenvolvido durante o curso [Flutter: dominando testes de integração](https://cursos.alura.com.br/course/flutter-dominando-testes-integracao) da Alura, o projeto testa o aplicativo Listin de ponta a ponta, simulando interações reais do usuário.

## Por que `integration_test` no Flutter?

Usamos o pacote `integration_test` porque ele roda dentro do próprio ambiente Flutter, permitindo testar widgets, navegação e integrações nativas com mais fidelidade do que ferramentas externas como Cypress.

Cypress é uma ótima ferramenta para aplicações web tradicionais, mas não é ideal para Flutter porque:

- não roda dentro da engine Flutter nem tem acesso direto ao ciclo de vida de widgets;
- no Flutter Web, a aplicação é renderizada em um canvas/draw surface, o que torna seletores DOM e interações do Cypress pouco confiáveis;
- não cobre Android e iOS nativos da mesma forma que um teste `integration_test`, que pode rodar em todos os targets suportados pelo Flutter.

O foco deste repositório é demonstrar como configurar e executar testes de integração e fim a fim no Flutter, incluindo a execução em navegadores com `flutter drive` e a preparação para ambientes de teste externos como Firebase Test Lab.

## 🚀 Visão Geral

- Aplicativo: Listin
- Tipo de teste: integração / E2E
- Plataforma principal: Flutter
- Ferramentas usadas: `flutter drive`, `integration_test`, `chromedriver`, `Firebase`

## 🎬 Demonstração

Abaixo, um GIF mostrando o projeto em execução:

![Demonstração do projeto](./assets/preview-integration-test-flutter.gif)

## 📁 Estrutura do projeto

- `lib/` — código-fonte do aplicativo
- `integration_test/` — testes de integração
- `test_driver/` — driver para execução de testes com `flutter drive`
- `android/`, `ios/`, `web/` — plataformas suportadas

## ✅ Pré-requisitos

1. Flutter instalado e configurado
   - [Flutter Docs](https://docs.flutter.dev/install)
2. Node.js instalado
   - [Node.js](https://nodejs.org/en)
3. Firebase CLI instalada
   - `npm install -g firebase-tools`
4. Firebase configurado para o projeto
   - [Firebase Console](https://console.firebase.google.com/)
5. chromedriver disponível no PATH

## 🔧 Configuração Firebase

1. Faça login no Firebase:

```bash
firebase login
```

2. Ative o `flutterfire_cli`:

```bash
dart pub global activate flutterfire_cli
```

3. Configure o Firebase no projeto:

```bash
flutterfire configure
```

> Certifique-se de que os arquivos `google-services.json` e `GoogleService-Info.plist` estejam posicionados em `android/app/` e `ios/Runner/`, respectivamente.

## 🧪 Como executar os testes de integração

1. Inicie o `chromedriver`:

```bash
chromedriver --port=4444
```

2. Execute o teste de integração:

```bash
flutter drive --driver=test_driver/integration_test.dart --target=integration_test/app_test.dart -d chrome
```

## 📌 Observações

- Testes de integração/E2E validam fluxos completos do aplicativo, incluindo a interação com a interface e serviços externos.
- Para rodar em outros ambientes (por exemplo, Firebase Test Lab), adapte a configuração de dispositivo e a pipeline de CI.

## 📚 Referências

- [Flutter integration tests](https://docs.flutter.dev/testing/integration-tests)
- [Firebase Test Lab](https://firebase.google.com/products/test-lab)
- [FlutterFire CLI](https://firebase.flutter.dev/docs/cli/)

## 📝 Licença

Projeto aberto para estudos e uso pessoal.
