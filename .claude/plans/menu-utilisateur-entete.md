# Plan — Paramètres et Aide dans le menu utilisateur de l'en-tête

Statut : **option en attente** (issue #35, décidé le 2026-12-01). Ne pas exécuter sans signal de l'utilisateur.

## Contexte

- Le menu déroulant de l'en-tête (`resources/js/components/app/EnteteUtilisateur.vue`) affiche `UserMenuContent.vue` : changement de rôle, Paramètres, langue FR/EN.
- La sidebar enseignant (`resources/js/components/app/AppSidebar.vue`, `buildGroupesEnseignant()`) contient encore un groupe `nav.settings` avec deux entrées : **Paramètres** (`editProfile.url()`) et **Aide** (`guide.url()`).

## Option retenue

Sortir **Paramètres** et **Aide** de la sidebar et les regrouper dans le menu utilisateur de l'en-tête.

## Étapes

1. `AppSidebar.vue` : supprimer le groupe `{ label: t('nav.settings'), items: [...] }` et les imports devenus inutiles (`Settings`, `CircleHelp`, `editProfile`, `guide`).
2. `UserMenuContent.vue` : Paramètres y est déjà ; ajouter une entrée **Aide** (`guide.url()`, icône `CircleHelp`, libellé `sidebar.help`) dans le même `DropdownMenuGroup`.
3. Vérifier `AppHeader.vue`, qui utilise aussi `UserMenuContent` : l'entrée Aide y apparaîtra aussi (acceptable ou à masquer par prop).
4. Vérifier le rôle étudiant : sa sidebar n'a pas ces entrées, il les obtiendra via l'en-tête (accès à `guide` à confirmer pour ce rôle).
5. ESLint + `vue-tsc` sur les fichiers modifiés, puis vérification dans le navigateur.

## Points ouverts au moment de l'enregistrement

- `UserMenuContent.vue` : `LogOut`, `logout`, `handleLogout` inutilisés depuis le retrait de la déconnexion du menu, et import `UserInfo.vue` mal ordonné (ESLint).
