# Yerz Café POS

A single-file point-of-sale for a café cashier. No build step, no server, no dependencies: open `index.html` and it works.

## Features

- **Register**: tap menu items, adjust quantities, apply a discount (AED or %), take cash or card, and see the total and the change due.
- **Receipts**: every sale produces a receipt you can copy.
- **Sales**: daily revenue, cash vs card, average order, best sellers and a receipt list.
- **CSV import**: import the menu from a file, drag-and-drop or pasted text, with a preview. Add to the current menu or replace it.
- **CSV export**: export the menu and the sales history.
- **AI assistant**: answers questions about prices, totals and sales, and can add a customer's order to the register. Bring your own key (Groq, OpenAI or any OpenAI-compatible API). A button copies a ready-made prompt (instructions, menu, sales, open order) for use in any other AI app.

## Run it

Open `index.html` in Chrome, Edge or Safari. To use it on a tablet or the shop computer, host it with GitHub Pages (below) and open the page address.

## Deploy with GitHub Pages

1. Create a new repository and push these files to the `main` branch.
2. In the repository go to **Settings → Pages** and set **Source** to **GitHub Actions**.
3. The included workflow publishes the site on every push. The address is shown in the workflow run.

## CSV format

The first row must be a header with `name`, `category` and `price`. `item`/`product`, `type`/`group` and `cost` are also accepted. See [`sample-menu.csv`](sample-menu.csv).

```csv
name,category,price
Flat White,Hot Drinks,22
Brownie,Desserts,12
```

## AI setup (Groq example)

1. Create a key at <https://console.groq.com>.
2. Open the **Assistant** tab, choose **Groq**, paste the key. The default model is `llama-3.3-70b-versatile`.
3. For another provider choose **Other OpenAI-compatible API** and enter its base URL (ending in `/v1`), model and key.

The key is stored in your browser's local storage and sent only to the provider you chose. Do not use a shared device, and do not commit a key to the repository.

## Data

Menu, sales, settings and the API key are saved in the browser on the device you use (`localStorage`). Clearing site data erases them, so export the sales CSV regularly.

## Customise

Everything is in `index.html`. The colour palette is defined as CSS variables at the top of the `<style>` block, and the default menu is the `DEFAULT_MENU` list in the script.

## License

MIT
