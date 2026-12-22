# Controle Digital — planta de pH (UFMG)

Trabalho da disciplina de Controle Digital (Engenharia de Controle e Automação, UFMG): modelagem e projeto de controladores digitais para uma planta de neutralização de pH, organizado por capítulos da apostila da disciplina.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/ph-dark.svg">
  <img src="docs/images/ph-light.svg" width="560" alt="Curva de titulação de pH cruzando o ponto neutro">
</picture>

O pH quase não muda e, perto do ponto neutro, salta de uma vez. É isso que torna a planta difícil de controlar. Curva ilustrativa.

**Status:** projeto acadêmico concluído, mantido como arquivo. Não há desenvolvimento ativo.

## Resultados do capítulo 2

<p>
  <img src="docs/images/capitulo2-resposta.png" width="49%" alt="pH ao longo do tempo depois de um degrau na vazão de base, do notebook do capítulo 2">
  <img src="docs/images/capitulo2-modelos.png" width="49%" alt="Resposta da planta comparada com modelos simulados, do notebook do capítulo 2">
</p>

Gráficos gerados pelo [capitulo2.ipynb](capitulo2.ipynb): a resposta do pH a um degrau na vazão de base, aos 10 minutos, e a comparação com os modelos.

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
