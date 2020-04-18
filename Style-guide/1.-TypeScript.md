# Use declaration files

Afin de représenter les objets métiers qui seront créés et manipulés dans l'ensemble de l'application (components, store et api), il est nécessaire de créer une déclaration de sa structure. Ceci permet de rendre le code plus robuste.

Ces fichiers auront pour suffixe `*.d.ts` et seront contenus dans le dossier `@types`.

```typescript
// @types/login.d.ts
declare interface LoginCredential {
  username: string;
  password: string;
}
```

Le nouveau type peut alors être utilisé de partout :

```typescript
// MyComponent.component.ts
credential: LoginCredential = {
    username: '',
    password: '',
};
```