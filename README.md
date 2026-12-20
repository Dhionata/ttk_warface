# ttk_warface

Calculadora em **Kotlin (JVM)** para análise de **TTK (Time-To-Kill)** e desempenho de armas do jogo **Warface** em cenários **PvP** e **Coop**, gerando relatórios estruturados (`TTK.txt`) compatíveis com o visualizador [`ttkWarfaceVisual`](https://github.com/Dhionata/ttkWarfaceVisual).

---

## ✨ Funcionalidades

- **Cálculo preciso de dano e TTK:** considera dano base, distância, multiplicadores por região corporal, cadência (RPM), modificadores de arma (`WeaponModifier`) e proteção de coletes/inimigos (`Set.SetsAndEnemy`).
- **Cobertura completa de classes:** analisa Fuzileiro, Engenheiro, Sniper, Médico e Pistolas para conjuntos PvP (`Sirocco`, `Nord`) e Coop (`Assault/CQB/Sniper`, `Demoman`, `Heavy Gunner`, `Spec-Ops`, `Fast Hybrid`, entre outros).
- **Exportação automática:** gera o relatório formatado em `~/Desktop/TTK.txt`.
- **Arquitetura SOLID:** separação em contratos e implementações (`IDamageCalculator`, `ITTKCalculator`, `WeaponAnalyzerService`, `WeaponPresenter`, `WeaponRepository`).

---

## 🛠️ Como Executar

### Pré-requisitos
- **JDK 21** ou superior.

### Comandos
```bash
# Executar e gerar ~/Desktop/TTK.txt
./gradlew run            # Linux/macOS
.\gradlew.bat run        # Windows

# Rodar os testes unitários
./gradlew test           # Linux/macOS
.\gradlew.bat test       # Windows
```

---

## 🔒 Segurança

Consulte [SECURITY.md](SECURITY.md) para reporte responsável de vulnerabilidades.

---

## 📄 Licença

Distribuído sob a licença **GNU General Public License v3.0 (GPL-3.0)**. Consulte [LICENSE](LICENSE) para detalhes.
