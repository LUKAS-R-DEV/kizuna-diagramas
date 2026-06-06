# KIZUNA — Diagramas UML

Diagramas [PlantUML](https://plantuml.com/) do sistema **KIZUNA** (TCC): arquitetura, classes, componentes, BPM, estados, ER, ORM e fluxos de navegação.

## Estrutura

```
├── arquitetura/              Contexto geral do sistema
├── fluxoNavegacao/           Autenticação e navegação por perfil
├── bpm/                      Processos de negócio (produção, inspeção)
├── classes/                  Diagramas de classes por domínio
├── componentes/              Gateway, mensageria, persistência
├── entidadeRelacionamentos/  ER PostgreSQL e MongoDB
├── estados/                  OP, inspeção, estoque
├── orm/                      Mapeamento JPA
├── wireframes/               Wireframes PlantUML
└── _legacy/                  Versões iniciais (referência)
```

## Visualizar e exportar

### VS Code / Cursor

Instale a extensão **PlantUML** e use `Alt+D` para preview.

### Linha de comando

```bash
# Debian/Ubuntu
sudo apt install plantuml graphviz

# Exportar um diagrama
plantuml arquitetura/contexto.wsd

# Exportar todos
find . -name '*.wsd' -o -name '*.puml' | xargs plantuml
```

### Online

Cole o conteúdo de um arquivo `.wsd` em [plantuml.com/plantuml](https://www.plantuml.com/plantuml/uml).

## Diagramas Mermaid (Apêndice D)

A cópia canônica em Mermaid para o TCC está no repositório principal:

`KIZUNA/docs/diagramas/mermaid/`

## Apêndices TCC

| Apêndice | Conteúdo |
|----------|----------|
| C | `KIZUNA/docs/tcc/APENDICE-C.md` — docker-compose, stack-up, .env |
| D | `KIZUNA/docs/tcc/APENDICE-D.md` — scripts Mermaid |

## Publicar no GitHub

```bash
git init
git add .
git commit -m "docs: diagramas PlantUML do KIZUNA"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/kizuna-diagramas.git
git push -u origin main
```
