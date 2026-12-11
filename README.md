# Controle Digital — planta de pH (UFMG)

Trabalho da disciplina de Controle Digital (Engenharia de Controle e Automação, UFMG): modelagem e projeto de controladores digitais para uma planta de neutralização de pH, organizado por capítulos da apostila da disciplina.

**Status:** projeto acadêmico concluído, mantido como arquivo. Não há desenvolvimento ativo.

## Conteúdo

- `capituloN.ipynb` — notebooks com o código, os comentários e as respostas dos exercícios de cada capítulo (1, 2 e 4–8). Os `.html`/`.pdf` com o mesmo nome são exportações desses notebooks.
- `pedroIvo_lista03.ipynb` e `pedroivo_lista0X.pdf` — listas de exercícios.
- `aula_pid_20240627/`, `aula_ee_20240806/` — notebooks de aula (PID/Nichols e espaço de estados).
- `modelo_planta_ph/` — modelo da planta de pH em MATLAB (`.m`) e versões em Python (`setup_pH.py`, `simrk_ph_*.py`, modelo linear em espaço de estados).
- `anexos/` — cálculos manuais, diagramas (Bode, Nyquist, Nichols, lugar das raízes) e respostas escritas à mão, nomeados `cXeY` (capítulo X, exercício Y).
- `apostila.pdf`, `Exercicios_pH_2.pdf` — material de apoio.

## Como executar

Requer Python 3 com Jupyter e as bibliotecas usadas nos notebooks:

```bash
pip install jupyter numpy scipy sympy matplotlib control
jupyter notebook capitulo1.ipynb
```

Os scripts `.m` em `modelo_planta_ph/` rodam no MATLAB (ou GNU Octave, com possíveis ajustes).

Para exportar um capítulo:

```bash
jupyter nbconvert --to html capitulo1.ipynb
jupyter nbconvert --to pdf capitulo1.ipynb   # requer uma distribuição LaTeX instalada
```

## Licença

MIT — ver [LICENSE](LICENSE).
