# سجل مهارات وأدوات الوكلاء

فهرس منسّق لمهارات `SKILL.md` وخوادم MCP وأدوات تنسيق الوكلاء وحزم Laravel، لمن يطوّر الأنظمة والبرمجيات مع وكلاء الذكاء الاصطناعي.

| المسار | الغرض |
| :--- | :--- |
| `registry/registry.json` | البيانات (المصدر الوحيد) |
| `registry/AGENT-SKILLS-REGISTRY.md` | نسخة مقروءة وقابلة للبحث، تُولَّد من JSON |
| `skills/registry-search/` | مهارة تعلّم الوكيل البحث في السجل |
| `scripts/` | البناء والتحقق |

## الاستخدام

```bash
python scripts/validate.py
python scripts/build_registry.py
python skills/registry-search/scripts/search.py mcp erp
```

## حالة المصدر

النسخة الأصلية محفوظة في `source/skills-repo.zip` كما وردت. تحتوي على 94 عنصراً موزعة على 8 رفوف، ومهارة واحدة قابلة للتشغيل باسم `registry-search`. شُغّل التحقق وإعادة بناء الفهرس بنجاح قبل النشر.

راجع `CONTRIBUTING.md` لإضافة العناصر.
