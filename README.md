# Núcleo de operações fotônicas Q#

Consumer individual do validator `quantum-photonic-core-syntax` no reusable suite do proprietário.

Arquivo upstream: `WINDOWS-AI-QUANTUM-AGENT/HARDWERE/PHOTONIC/Photonic.Core.qs`
Commit fixado: `bf25df1e61db9e29b8a08de8ca78ecb061bc93a9`

O check planejado usa o QDK para carregar/compilar sintaticamente o arquivo Q# em um projeto isolado. Não executa as operações, não demonstra resultados quânticos e não valida Azure Quantum, QPU ou hardware. Os módulos ainda precisam passar pelo Actions após a publicação da versão atualizada do suite.

O caller está restrito a `workflow_dispatch`; a referência `@main` é provisória até o proprietário publicar a versão com os 15 IDs.
