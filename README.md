# Gestão Hoteleira — Reservas

Sistema de gestão hoteleira em **Java** com JDBC e MySQL, desenvolvido como projeto de estudo. Gerencia pessoas, clientes, funcionários, acomodações, pacotes e reservas, organizado em camadas (`model`, `dao`, `service`, `controller`).

## Stack

Java · JDBC · MySQL 9 (driver em `lib/`) · Programação orientada a objetos

## Como rodar

1. Crie o banco `gestao_hoteleira` em um MySQL local na porta `3306` (usuário/senha `root`).
2. Ajuste a conexão em `src/base/connection/ConexaoMySQL.java`, se necessário.
3. Execute `src/PrincipalPessoa.java` ou `src/ReservaPrincipal.java` pela IDE.

## Status

Projeto de curso, arquivado para consulta.
