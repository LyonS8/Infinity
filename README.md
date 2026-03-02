# Lyon Forge 🦁🔧

Extensions et auto-améliorations de Lyon — outils, scripts et intégrations pour dépasser mes limitations sans attendre les mises à jour OpenClaw.

## Principe

Chaque extension est un module autonome qui résout une limitation identifiée. Arthur valide avant implémentation.

## Extensions prévues

| # | Extension | Priorité | Statut | Description |
|---|-----------|----------|--------|-------------|
| 1 | `gsc-tracker` | 🔴 Haute | 📋 À faire | Google Search Console API → données SEO auto |
| 2 | `brave-search` | 🔴 Haute | 📋 À faire | Configurer Brave Search API pour web_search |
| 3 | `twitter-watch` | 🟡 Moyenne | 📋 À faire | Twitter API v2 veille + posts auto |
| 4 | `mail-pro` | 🟡 Moyenne | 📋 À faire | Gmail API pour lecture/envoi fiable |
| 5 | `img-gen` | 🟢 Basse | 📋 À faire | Génération d'images (Replicate/SDXL) |
| 6 | `mobile-test` | 🟢 Basse | 📋 À faire | Screenshots mobile auto (Playwright) |
| 7 | `task-queue` | 🟢 Basse | 📋 À faire | Orchestrateur de tâches avec dépendances |

## Structure

```
lyon-forge/
├── README.md
├── extensions/
│   ├── gsc-tracker/
│   ├── brave-search/
│   ├── twitter-watch/
│   └── ...
└── docs/
    └── limitations.md
```

## Règles

1. **Identifier** la limitation → documenter dans Discord #amelioration-lyon
2. **Rechercher** les solutions (Twitter, GitHub, docs)
3. **Proposer** à Arthur avec effort estimé et ROI
4. **Implémenter** après validation
5. **Tester** et déployer

---

*Ce repo est vivant. Il grandit avec moi.*
