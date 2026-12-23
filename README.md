# Anthony Oliveira

I build tools for Brazilian public data and test whether new AI and quantum methods really beat the simple ones.

Undergraduate researcher in AI and Software Engineering at the **Federal University of Paraná (UFPR)** and partner at [Alatus Soluções Digitais](https://alatus.ia.br).

[LinkedIn](https://www.linkedin.com/in/anthony-oliveira-07327a250/) · [Lattes](http://lattes.cnpq.br/0461010539011870) · [Alatus](https://alatus.ia.br) · [🇧🇷 Português](#português)

## Featured: b3-ir

**Brazilian stock market taxes, computed on your own computer.** It reads brokerage notes and B3 statements, then works out average cost, monthly tax and the annual return. Every rule links to the text of the law, and nothing leaves your machine.

[**Download for Windows, macOS or Linux**](https://github.com/StaffeToxic/b3-ir/releases/latest) · [Code](https://github.com/StaffeToxic/b3-ir)

<a href="https://github.com/StaffeToxic/b3-ir"><img src="https://raw.githubusercontent.com/StaffeToxic/b3-ir/main/docs/img/demo.gif" alt="b3-ir: year summary, monthly calculation and annual return" width="720"></a>

## Research

| Question | What I found |
|---|---|
| [Can tensor networks shrink Portuguese language models?](https://github.com/StaffeToxic/tensor-llm-ptbr) | **Not better than quantization.** On Tucano-160m, int8 cut the weights 1.53× and almost kept the original perplexity (19.3 vs. 18.9). The best tensor network cut 1.16× and reached 57.7. |
| [Are optimized wave farm layouts really better?](https://github.com/StaffeToxic/qpso-wec-layout) | **Not over the best known layout.** One model promised +4.85%. When a second model had to agree, the gain fell to +0.10%. |
| [Does grammar help a quantum model tell who did what?](https://github.com/StaffeToxic/qnlp-ptbr) | **Yes, but it only ties with a classical network** on the standard test. Without the grammar, it drops to near chance. Also run on real IBM quantum processors. |
| [What do Qiskit's optimization levels cost?](https://github.com/StaffeToxic/quantum-circuit-bench) | On a line of qubits, level 2 cut the median two-qubit gates **from 13.5 to 5**, at about twice the compile time of level 0. |

## Tools and open data

- [**edital-evidence**](https://github.com/StaffeToxic/edital-evidence) searches UFPR academic notices and cites the exact PDF page. It says so when it finds no evidence.
- [**normas-cvm**](https://github.com/StaffeToxic/normas-cvm) turns the rules of the Brazilian securities regulator into versioned Markdown. *Early release.*
- [**pagequake**](https://github.com/StaffeToxic/pagequake) finds out whether a paginated API loses or repeats records when data changes. Written in Go.
- [**rasura**](https://github.com/StaffeToxic/rasura) recovers illegible digits in Brazilian invoice keys and bank slips. Written in Rust.

I also work on **Manna Metaverse**, a Meta Quest lab where students assemble a PC (private repository).

## Stack and languages

**AI and optimization:** Python, NumPy, pandas, scikit-learn, Qiskit<br>
**VR:** Unity, C#, OpenXR<br>
**Web and DevOps:** TypeScript, Next.js, Docker, GitHub Actions<br>
**Languages:** Portuguese (native), English (B2, Michigan MET), French (B1, reading)

---

## Português

Crio ferramentas para dados públicos brasileiros e testo se métodos novos de IA e de computação quântica superam mesmo os mais simples.

Sou estudante e pesquisador de IA e Engenharia de Software na **UFPR**, em Jandaia do Sul, e sócio da [Alatus Soluções Digitais](https://alatus.ia.br).

<details>
<summary><b>Ver os projetos em português</b></summary>

### Destaque: b3-ir

**Imposto de Renda de ações, FIIs e ETFs, calculado no seu computador.** Lê notas de corretagem e extratos da B3 e calcula preço médio, DARF e declaração anual. Cada regra aponta para o texto da lei, e nada sai da sua máquina. [Baixar](https://github.com/StaffeToxic/b3-ir/releases/latest) · [Código](https://github.com/StaffeToxic/b3-ir)

### Pesquisa

| Pergunta | O que encontrei |
|---|---|
| [Redes tensoriais encolhem modelos de linguagem em português?](https://github.com/StaffeToxic/tensor-llm-ptbr) | **Não melhor que a quantização.** No Tucano-160m, o int8 reduziu os pesos 1,53× e quase manteve a perplexidade original (19,3 contra 18,9). A melhor rede tensorial reduziu 1,16× e chegou a 57,7. |
| [Layouts otimizados de parques de ondas são mesmo melhores?](https://github.com/StaffeToxic/qpso-wec-layout) | **Não em relação ao melhor layout conhecido.** Um modelo prometia +4,85%. Quando um segundo modelo precisou concordar, o ganho caiu para +0,10%. |
| [A gramática ajuda um modelo quântico a saber quem fez o quê?](https://github.com/StaffeToxic/qnlp-ptbr) | **Sim, mas ele só empata com uma rede clássica** no teste padrão. Sem a gramática, cai para perto do acaso. Também rodou em processadores quânticos reais da IBM. |
| [Quanto custa cada nível de otimização do Qiskit?](https://github.com/StaffeToxic/quantum-circuit-bench) | Em qubits ligados em linha, o nível 2 reduziu a mediana de portas de dois qubits **de 13,5 para 5**, com cerca do dobro do tempo de compilação do nível 0. |

### Ferramentas e dados abertos

- [**edital-evidence**](https://github.com/StaffeToxic/edital-evidence) busca em editais da UFPR e cita a página exata do PDF. Quando não encontra evidência, avisa.
- [**normas-cvm**](https://github.com/StaffeToxic/normas-cvm) reúne normas da CVM em Markdown versionado. *Versão inicial.*
- [**pagequake**](https://github.com/StaffeToxic/pagequake) descobre se uma API paginada perde ou repete registros quando os dados mudam. Escrito em Go.
- [**rasura**](https://github.com/StaffeToxic/rasura) recupera dígitos ilegíveis de chaves de NF-e e boletos. Escrito em Rust.

Também trabalho no **Manna Metaverse**, laboratório em realidade virtual onde estudantes montam um computador (repositório privado).

</details>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/StaffeToxic/StaffeToxic/output/github-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/StaffeToxic/StaffeToxic/output/github-snake.svg">
    <img alt="Animation of my GitHub contributions" src="https://raw.githubusercontent.com/StaffeToxic/StaffeToxic/output/github-snake.svg">
  </picture>
</p>
