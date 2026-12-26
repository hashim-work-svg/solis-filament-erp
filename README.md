# Solis Commerce ERP — Laravel & Filament Operations Panel

**Solis Commerce ERP** is a full-featured multi-panel enterprise admin and operations ERP built with **Laravel 13**, **Filament v5**, **Livewire**, **PHP 8.4+**, and **SQLite / PostgreSQL**.

![Solis Commerce ERP Preview](./screenshots/preview.png)

![Solis Commerce ERP Orders Table](./screenshots/secondary.png)

> **Attribution:** Customized from the MIT-licensed [`filamentphp/demo`](https://github.com/filamentphp/demo) template. Original MIT copyright and [`LICENSE.md`](./LICENSE.md) are preserved intact.

## Modules & Patterns

- **Commerce & Shop ERP:** Products, multi-step order creation wizard, customers, brands, categories, Spatie Media Library uploads, reactive order line-item repeaters, query-builder filters, table grouping, soft deletes, and revenue/order trend charts.
- **HR & Projects Suite:** Employees, hierarchical departments, leave request inline workflows, expenses with repeatable line items and approval states, projects with builder blocks, tasks, and billable timesheets.
- **Editorial Blog CMS:** Posts with rich-text WYSIWYG editing, sub-navigation tabs, nested comments manager, Spatie Tags, and CSV import/export actions.
- **Global Search & Multi-Panel:** `Cmd+K` / `Ctrl+K` global search, sidebar navigation badges, database notifications, and a multi-tenant `/app` panel.

## Local Setup

```bash
git clone https://github.com/hashim-work-svg/solis-filament-erp.git
cd solis-filament-erp
composer install
composer setup
npm install
npm run build
php artisan serve
```

Demo login credentials (seeded locally):

- **Email:** `admin@filamentphp.com`
- **Password:** `demo.Filament@2021!`

## Tech Stack

- **Backend:** Laravel 13, PHP 8.4+, SQLite / PostgreSQL
- **Admin Framework:** Filament v5, Livewire, Alpine.js
- **Styling:** Tailwind CSS v4 (Teal enterprise palette, Light & Dark modes)
- **Packages:** Spatie Media Library, Spatie Settings, Spatie Tags, Laravel Trend

## License

Licensed under the [MIT License](./LICENSE.md). Customized from the MIT-licensed `filamentphp/demo` template.
