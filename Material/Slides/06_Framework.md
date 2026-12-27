---
title: "Webengineering I - Frameworks"
topic: "Webengineering_1_1_6"
author: "Silas Schnurr"
theme: "metropolis"
fonttheme: "structurebold"
fontsize: 12pt
urlcolor: BrickRed
linkcolor: BrickRed
aspectratio: 169
lang: de-DE
numbersections: true
plantuml-format: svg
toc: true
section-titles: true
...

# JavaScript Frameworks

## Zielsetzung

- Steigerung der Effizienz und Produktivität
- Klare Anwendungsstruktur und Best Practices
- Wiederverwendbarkeit und Wartbarkeit, Vermeidung von Redundanzen
- Leistungsoptimierung
- Skalierbarkeit

## Angular, React und Vue - Gemeinsamkeiten

- Komponentenbasierte Architektur: Sie alle nutzen Komponenten als Bausteine für die Benutzeroberfläche
- Reaktivität: Jedes Framework bietet Mechanismen zur automatischen Aktualisierung der Benutzeroberfläche bei Datenänderungen
- Virtual DOM oder ähnliche Optimierungen: alle Frameworks verwenden eine Form des Virtual DOM oder ähnliche Techniken zur Leistungsoptimierung

## Angular - Allgemein

- Entwickelt von Google
- Umfassendes Framework mit einer steilen Lernkurve, aber großer Leistungsfähigkeit für komplexe Anwendungen
- TypeScript als Hauptsprache
- Architektur: Folgt dem MVC-Muster (Model-View-Controller)
- Dependency Injection: Ein mächtiges Feature für die Verwaltung von Abhängigkeiten
- Angular Signals: Reaktivität durch primitive Werte, die sich im Laufe der Zeit ändern können und automatisch die Benutzeroberfläche aktualisieren

Angular ist ideal für große, komplexe Anwendungen

## Angular - Reaktivität mit signals

```typescript
import { Component, signal } from "@angular/core";

@Component({
  selector: "app-counter",
  template: ` <p>Count: {{ count() }}</p>
    <button (click)="increment()">Increment</button>`,
})
export class CounterComponent {
  count = signal(0);

  increment() {
    this.count.update((value) => value + 1);
  }
}
```

## Angular - Komponenten

```typescript
import { Component, signal } from "@angular/core";
import { CustomComponent } from "./custom";
@Component({
  selector: "app-counter",
  template: ` <p>Count: {{ count() }}</p>
    <button (click)="increment()">Increment</button>
    <app-custom-component></app-custom-component>`,
})
export class CounterComponent {
  count = signal(0);
  increment() {
    this.count.update((value) => value + 1);
  }
}
```

## Angular - Dependency Injection: data.service.ts

```typescript
import { Injectable } from "@angular/core";

@Injectable({
  providedIn: "root",
})
export class DataService {
  getData() {
    return "Hallo vom DataService!";
  }
}
```

## Angular - Dependency Injection: hello.component.ts

```typescript
import { Component } from "@angular/core";
import { DataService } from "./data.service";

@Component({
  selector: "app-hello",
  template: `<h1>Hallo!</h1>`,
})
export class HelloComponent {
  constructor(private service: DataService) {
    console.log(this.service.getData());
  }
}
```

## React - Allgemein

- Entwickelt von Facebook, wirbt mit Flexibilität und großem Ökosystem
- JavaScript Bibliothek, in Kombination mit Next.js ein vollwertiges Framework
- JSX: Ermöglicht das Schreiben von HTML-ähnlichem Code in JavaScript
- Hooks: Bieten eine mächtige Möglichkeit, Zustand und Nebeneffekte in funktionalen Komponenten zu verwalten
- Ökosystem: Hat eine große Auswahl an Drittanbieter-Bibliotheken

## React - Reaktivität mit Hooks

```jsx
import React, { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

## React - Komponenten

```jsx
import React from "react";

function SimpleComponent() {
  const greeting = "Hallo, React!";
  return (
    <div>
      <h1>{greeting}</h1>
      <p>Dies ist eine einfache React-Komponente mit JSX.</p>
    </div>
  );
}
export default SimpleComponent;
```

## React - JSX

```jsx
import React, { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

## Vue - Allgemein

- Wirbt mit Entwicklerfreundlichkeit durch Flexibilität
- Template-Syntax: Verwendet eine HTML-basierte Template-Syntax
- Reaktivität: Bietet ein einfaches, aber leistungsfähiges Reaktivitätssystem
- Composition API: Ähnlich wie React Hooks, ermöglicht eine bessere Organisation von Logik in Komponenten

## Vue - Reaktivität

```html
<script setup>
  import { ref } from "vue";
  const count = ref(0);
  function increment() {
    count.value++;
  }
</script>
<template>
  <button @click="increment">{{ count }}</button>
</template>
```

## Vue - Komponenten: Component.vue

```html
<script setup>
  const emit = defineEmits(["response"]);
  emit("response", "hello from component");
</script>
<template>
  <h2>Component</h2>
</template>
```

## Vue - Komponenten: App.vue

```html
<script setup>
  import { ref } from "vue";
  import Comp from "./Component.vue";
  const componentMsg = ref("No component msg yet");
</script>

<template>
  <Comp @response="(msg) => (componentMsg = msg)" />
  <p>{{ componentMsg }}</p>
</template>
```

# Vue Grundlagen

## Was ist Vue?

- Vue ist ein JavaScript-Framework zur Erstellung interaktiver Benutzeroberflächen.
- Vue baut auf Standard-HTML, CSS und JavaScript auf.
- **Deklarativ**: Das Template beschreibt, wie die Oberfläche zu einem bestimmten Zustand aussieht.
- **Reaktiv**: Ändert sich der Zustand, aktualisiert Vue automatisch die betroffenen Stellen im DOM.
- Vue lässt sich schrittweise einsetzen: von einer einzelnen Komponente bis zur kompletten Single Page Application.

> [Referenz von vuejs.org](https://vuejs.org/guide/introduction.html)

## Single-File Components (SFC)

- Eine Komponente ist eine Datei mit der Endung `.vue`
- Sie besteht aus drei Blöcken, die ihr aus den letzten Vorlesungen kennt:
  - `<script setup lang="ts">`: Logik in TypeScript
  - `<template>`: Struktur in HTML
  - `<style scoped>`: Darstellung in CSS
- Der Browser versteht `.vue`-Dateien nicht direkt
  - Das Build-Werkzeug Vite übersetzt sie in JavaScript und CSS

> [Referenz von vuejs.org](https://vuejs.org/guide/scaling-up/sfc.html)

## Beispiel Komponente

```html
<script setup lang="ts">
const greeting = "Hallo, Vue!";
</script>

<template>
  <h1>{{ greeting }}</h1>
  <p>Dies ist eine einfache Vue-Komponente.</p>
</template>

<style scoped>
h1 { color: olive; }
</style>
```

## Neues Projekt erstellen und ausführen

- Für die Projektarbeit: Vorlage [Template_Vue](https://github.com/DHBW-KA-Webengineering/Template_Vue) verwenden (enthält bereits Build und Veröffentlichung über GitHub Actions)
- Alternativ `npm create vue@latest` ausführen. Ein Assistent begleitet die Projekterstellung.
- `npm install` und danach `npm run dev` im Projektverzeichnis ausführen

> Hinweis: Node muss installiert sein.

> [Referenz von vuejs.org](https://vuejs.org/guide/quick-start.html)

## Projektstruktur

Struktur eines neu erstellten Projekts:

- index.html (einzige HTML-Seite der Anwendung)
- public (Statische Inhalte, welche bereitgestellt werden sollen)
- src
  - main.ts (Einstiegspunkt der Anwendung)
  - App.vue (Wurzelkomponente)
  - components (Wiederverwendbare Komponenten)
  - views (Seiten, die über den Router erreichbar sind)
  - router/index.ts (Zuordnung von URLs zu Seiten)
  - assets (CSS-Dateien und Bilder)
- vite.config.ts (Konfigurationsdatei für das Build-Werkzeug Vite)
- package.json (Projektreferenzen und Skripte)

## Einstiegspunkt

- `index.html` enthält nur ein leeres Element: `<div id="app"></div>`
- `main.ts` erzeugt die Anwendung und hängt sie in dieses Element ein

```ts
import { createApp } from "vue";
import App from "./App.vue";
import router from "./router";

createApp(App).use(router).mount("#app");
```

- Alles Weitere erzeugt Vue zur Laufzeit im DOM

## Rendering und Reaktivität

- Vue übersetzt das Template in JavaScript und merkt sich, welche Stellen von welchem Zustand abhängen.
- Ändert sich der Zustand, berechnet Vue nur die betroffenen Teile neu und aktualisiert das DOM.
- Entwickler geben nur an, wie die Oberfläche in einem bestimmten Zustand aussehen soll.
  - Kein manuelles `createElement`, `appendChild` oder `innerHTML` wie in der letzten Vorlesung
- Dieser deklarative Ansatz macht die UI-Entwicklung einfacher und reduziert Fehler.

# Vue Komponenten

## Verwenden einer Komponente

- Komponenten werden importiert und im Template wie ein HTML-Element verwendet
- Komponenten-Namen beginnen mit einem Großbuchstaben (z.B. SimpleComponent)
- Komponenten können beliebig verschachtelt und wiederverwendet werden

```html
<script setup lang="ts">
import SimpleComponent from "./SimpleComponent.vue";
</script>

<template>
  <SimpleComponent />
</template>
```

## Template-Syntax (1)

- `{{ ausdruck }}`: fügt einen Wert als Text ein
- `:attribut="ausdruck"`: bindet ein Attribut an einen Wert
- `@ereignis="handler"`: reagiert auf ein Ereignis

```html
<template>
  <h1>{{ title }}</h1>
  <img :src="imageUrl" :alt="title" />
  <button @click="save">Speichern</button>
</template>
```

> [Referenz von vuejs.org](https://vuejs.org/guide/essentials/template-syntax.html)

## Template-Syntax (2)

- `v-if` / `v-else`: zeigt Elemente nur unter einer Bedingung an
- `v-for`: erzeugt ein Element für jeden Eintrag einer Liste
  - `:key` identifiziert die Einträge eindeutig

```html
<template>
  <p v-if="todos.length === 0">Keine Aufgaben vorhanden</p>
  <ul v-else>
    <li v-for="todo in todos" :key="todo.id">
      {{ todo.title }}
    </li>
  </ul>
</template>
```

## Props und State

- Props sind Eingaben für Komponenten. Sie werden von der Elternkomponente gesetzt und in der Komponente nicht verändert.
- State speichert veränderliche Daten innerhalb einer Komponente. Er gibt der Komponente „Gedächtnis“ für Daten, die sich ändern können.
- Damit Vue Änderungen am State bemerkt, muss er reaktiv sein. Dafür gibt es `ref()`.

## Reaktivität (1)

Beispiel ohne `ref`:

```html
<script setup lang="ts">
let count = 0;
</script>

<template>
  <button @click="count++">Count: {{ count }}</button>
</template>
```

Probleme:

- `count` wird zwar erhöht, Vue bemerkt die Änderung aber nicht
- Keine automatische Aktualisierung der Anzeige

## Reaktivität (2): ref

- `ref()` macht einen Wert reaktiv: Vue bemerkt, wenn er sich ändert
- Im Script erfolgt der Zugriff über `.value`, im Template direkt

```html
<script setup lang="ts">
import { ref } from "vue";
const count = ref(0);
const increment = () => count.value++;
</script>

<template>
  <button @click="increment">Count: {{ count }}</button>
</template>
```

## Reaktivität (3): computed

- `computed()` leitet einen Wert aus anderem State ab
- Der Wert wird automatisch neu berechnet, wenn sich der State ändert

```html
<script setup lang="ts">
import { computed, ref } from "vue";
const todos = ref([{ title: "Folien lesen", done: false }]);
const open = computed(() => todos.value.filter((t) => !t.done));
</script>

<template>
  <p>{{ open.length }} offene Aufgaben</p>
</template>
```

## Props

- Props werden mit `defineProps` deklariert, die Typen kommen aus TypeScript

```html
<script setup lang="ts">
defineProps<{ title: string; done?: boolean }>();
</script>

<template>
  <li :class="{ done }">{{ title }}</li>
</template>
```

- Verwendung in der Elternkomponente:

```html
<TodoItem title="Folien lesen" :done="true" />
```

## Events

- Kinder ändern Daten der Eltern nicht direkt, sondern melden ein Ereignis
- Daten fließen über Props nach unten, Ereignisse nach oben

```html
<script setup lang="ts">
defineProps<{ id: number; title: string }>();
const emit = defineEmits<{ remove: [id: number] }>();
</script>

<template>
  <li>
    {{ title }} <button @click="emit('remove', id)">x</button>
  </li>
</template>
```

## Formulare

- `v-model` verbindet ein Eingabefeld in beide Richtungen mit dem State
  - Eingaben ändern den State, Änderungen am State ändern das Eingabefeld

```html
<script setup lang="ts">
import { ref } from "vue";
const title = ref("");
</script>

<template>
  <input v-model="title" placeholder="Neue Aufgabe" />
  <p>Eingabe: {{ title }}</p>
</template>
```

## Daten laden

- `onMounted` führt Code aus, sobald die Komponente im DOM eingehängt ist
- Typischer Einsatz: Daten mit `fetch` von einer API laden

```html
<script setup lang="ts">
import { onMounted, ref } from "vue";
const url = "https://pokeapi.co/api/v2/pokemon/25";
const name = ref("");
onMounted(async () => {
  const response = await fetch(url);
  name.value = (await response.json()).name;
});
</script>
```

## Styling

- `<style scoped>` enthält normales CSS, das nur für die eigene Komponente gilt
  - Kein Konflikt mit gleichnamigen Klassen anderer Komponenten (hilfreich im Team)
- Globale Styles (z.B. Schriftarten und Farben) gehören in eine zentrale CSS-Datei

```html
<style scoped>
.button {
  background-color: olive;
}
.button:hover {
  background-color: #556b2f;
}
</style>
```

# Vue Navigation

## Vue Router (1)

- Eine Single Page Application besteht aus nur einer HTML-Seite
- Der Router zeigt abhängig von der URL eine andere Komponente an
- Die Routen werden zentral in `src/router/index.ts` definiert

```ts
const router = createRouter({
  history: createWebHashHistory(),
  routes: [
    { path: "/", component: HomeView },
    { path: "/about", component: AboutView },
  ],
});
```

> [Referenz von router.vuejs.org](https://router.vuejs.org/guide/)

## Vue Router (2)

- `<RouterView />` markiert die Stelle, an der die Komponente der aktuellen Route angezeigt wird
- Alles außerhalb davon (z.B. Header und Navigation) bleibt beim Seitenwechsel bestehen
- Hash-Modus (`createWebHashHistory`): URLs der Form `/#/about`
  - Funktioniert auf GitHub Pages ohne weitere Konfiguration
  - Alternative `createWebHistory`: „schöne“ URLs, der Server muss dafür aber jede URL auf `index.html` umleiten

> [Referenz von router.vuejs.org](https://router.vuejs.org/guide/essentials/history-mode.html)

## Dynamische Routen

- Abschnitte mit Doppelpunkt sind dynamische Parameter

```ts
{ path: "/blog/:id", component: BlogPost }
```

```html
<script setup lang="ts">
import { useRoute } from "vue-router";
const route = useRoute();
</script>

<template>
  <h1>Beitrag: {{ route.params.id }}</h1>
</template>
```

## Navigation zwischen Seiten

- Zur Navigation zwischen Seiten nutzt man die RouterLink-Komponente.
- RouterLink ersetzt das HTML-a-Tag: Die Ansicht wechselt, ohne dass die Seite neu geladen wird.

```html
<template>
  <nav>
    <RouterLink to="/">Start</RouterLink>
    <RouterLink to="/about">Über uns</RouterLink>
    <RouterLink to="/blog/123">Blog-Beitrag</RouterLink>
  </nav>
</template>
```

## Navigation programmatisch

- RouterLink deckt die meisten Routing-Anforderungen ab
- Wenn dennoch im Code navigiert werden muss, ist [useRouter](https://router.vuejs.org/guide/essentials/navigation.html) zu verwenden

```html
<script setup lang="ts">
import { useRouter } from "vue-router";
const router = useRouter();
</script>

<template>
  <button @click="router.push('/about')">Mehr lesen</button>
</template>
```
