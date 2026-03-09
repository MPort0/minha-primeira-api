# API Escola - Node.Js + Experss
APU REST simples para gerenciar alunos e professores

##Pré-réquisitos
- Node.Js instalado

## Como rodar

###Instalar dependências
```bash
npm i
```

###Iniciar o servidor
```bash
npm index.js
```
### Acessar
Abra o navegador em :`http://localhost:3000`

##Endpoints

## Alunos
| Método | Endpoint | Descrição |
| ------ | -------- | --------- |
| GET |`/alunos`| Lista todos os alunos |
| GET | `/alunos/:id` | Cria um novo aluno |
| POST | `/alunos` | Cria um novo aluno |
| PUT | `/alunos/:id` | Atualiza um aluno |
| DELETE |`/alunos/:id`| Remove um aluno |

### Professores
| Método | Endpoint | Descrição |

| GET |`/professores`| Lista todos os professores |
| POST | `/professores` | Cria um novo professor |
| PUT | `/professores/:id` | Atualiza um professor |
| DELETE | `/professores/:id` | Deletar um professor |

## Tecnologias
-Node.Js
-Express

## Notas
-Os dados são armazenados em memória (reiniciar o servidor apaga tudo)
