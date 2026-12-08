# Music Admin — Vue Front End

Admin console front end for a music app, built with **Vue 2** and **Vuetify**. It has a sidebar layout with nested menus, a dashboard with **ECharts**, and pages for songs, playlists, roles and menus. It was built alongside the [cloud-music-admin](https://github.com/yzh888/cloud-music-admin) backend.

## Features

- **Layout**: Vuetify app bar and navigation drawer; the menu tree comes from the Vuex store
- **Menus and permissions**: the menu tree (Music management; Permission management with roles and menus) is defined in the Vuex store, and `util/auth.js` checks a key against the permission list saved at login
- **Login**: Muse UI form with validation; the token and user are kept in Vuex and `localStorage`
- **Pages**: Dashboard (charts), Music List, Music, Role, Menu, About, plus a 404 page
- **Charts**: ECharts registered globally as `this.$echarts`

## Tech Stack

| Layer | Technologies |
|---|---|
| Framework | Vue 2.6, Vue Router 3, Vuex 3 |
| UI | Vuetify 2, Muse UI, Element UI, MDUI |
| Charts / HTTP | ECharts 4, Axios (vue-axios) |
| Tooling | Vue CLI 4, ESLint + Prettier, Sass |

## Project Structure

```
src/
├── views/        Layout, Dashboard, Login, MusicList, Music, Role, Menu, About, 404
├── components/   MyCard, MyList and other shared components
├── router/       routes (Layout with nested pages)
├── store/        Vuex: token, user and the menu trees
├── plugins/      Vuetify setup
└── util/auth.js  permission check helper
```

## Running Locally

```bash
npm install
npm run serve     # dev server with hot reload
npm run build     # production build in dist/
npm run lint
```
