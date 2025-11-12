# ACCESSIBILITY EVIDENCE & CHECKLIST (WCAG 2.1 AA)

Checklist aplicado:
- [x] Uso de landmarks (banner, navigation, main, contentinfo)
- [x] Skip-link para pular conteúdo
- [x] Navegação por teclado em todos os controles e links
- [x] Aria-live para listas dinâmicas (#project-list)
- [x] Botões com aria-pressed para estados (alto contraste e modo escuro)
- [x] Contraste: esquema padrão e alto contraste disponível (ver `css/styles.min.css`)
- [ ] Testes com leitores de tela (NVDA/VoiceOver) - recomendado realizar manualmente
- [x] Foco visível e consistente (outline customizado)

Recomendações de testes:
- Validar contraste com ferramenta (ex.: WCAG Contrast Checker).
- Rodar Lighthouse Accessibility e auditorias manuais com leitores de tela.
- Testar navegação apenas com teclado (Tab / Shift+Tab / Enter / Space).
