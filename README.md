# Posyon

QR menus, table orders, a kitchen screen and bills for cafes and restaurants, all in one place.

**[posyon.com](https://posyon.com)** · [Try a sample menu](https://menu.posyon.com/q/sqr_harbiye_01)

![A dish on the guest menu](images/cover.jpg)

## Who uses which screen

- **Guests** scan the code on the table, read the menu in Turkish, English, German, Russian or Arabic, order, and call the waiter.
- **Waiters** take orders and answer calls from their phone.
- **The kitchen** sees new orders as they come in.
- **The owner** looks after the menu, tables, bills, stock, expenses and staff.

<table>
  <tr>
    <td width="50%"><img src="images/kds.jpg" alt="Kitchen screen with open orders"></td>
    <td width="50%"><img src="images/tables.jpg" alt="Tables and their open orders"></td>
  </tr>
  <tr>
    <td><img src="images/menu-editor.jpg" alt="Editing a dish next to its preview"></td>
    <td align="center"><img src="images/guest-ar.jpg" width="45%" alt="The guest menu in Arabic"></td>
  </tr>
</table>

The restaurant in the screenshots is a demo.

## Things I had to solve

- **The same order sent twice.** Phones lose signal and people tap again. Each order carries a key, so a repeat returns the first order instead of making a new one.
- **Screens that miss an update.** Changes are saved together with the order. A kitchen screen that was offline picks up where it left off.
- **Old bills and new prices.** An order keeps the prices from the moment it was placed.

## Built with

Next.js, React, TypeScript, PostgreSQL, Tailwind CSS, Vitest and Playwright. It runs on Fly.io.

This is a product I'm still building, so the source is private. This page is here to show what it does.
