# SPACED REPETITION APP

## O QUE É?

Um aplicativo baseado no método de Repetição Espaçada, inspirado na Curva do Esquecimento de Ebbinghaus.
O objetivo é ajudar estudantes a memorizar conteúdos de forma eficiente, enviando lembretes em intervalos estratégicos de revisão: 1 dia, 7 dias, 30 dias e 180 dias após o estudo inicial.

## COMO FUNCIONA

O usuário registra um conteúdo estudado (título, descrição, tags, links, notas).
O aplicativo gera automaticamente um cronograma de revisões:
Dia 0: Estudo inicial
Dia +1: Primeira revisão
Dia +7: Segunda revisão
Dia +30: Terceira revisão
Dia +180: Quarta revisão
O usuário recebe notificações lembrando de revisar no dia certo.
Após a revisão, o usuário marca como concluída.

## FUNCIONALIDADES PRINCIPAIS

1. Cadastro de conteúdos estudados.
2. Agenda automática de revisões baseada em intervalos fixos.
3. Notificações push para lembrar o usuário.
4. Histórico de estudos e revisões concluídas.
5. Feedback sobre a dificuldade da lembrança (fácil, difícil, esqueci).

## TECNOLOGIAS SUGERIDAS

Frontend mobile: Flutter ou React Native.
Backend (opcional): Node.js, Django ou Firebase.
Banco de dados: SQLite (local) ou Firestore (cloud).
Notificações: Firebase Cloud Messaging, OneSignal ou APIs nativas.
Sistema de gamificação (pontos, conquistas).
Exportação e importação de dados.
Compartilhamento de conteúdos com outros usuários.
Algoritmo adaptativo que ajusta os intervalos de acordo com a performance do usuário.
