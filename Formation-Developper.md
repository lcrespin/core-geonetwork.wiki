# Install Geonetwork

* Go to https://github.com/geonetwork/core-geonetwork
* Fork the repo in your github account
* Clone the project `git clone --recursive git@github.com:lcrespin/core-geonetwork.git`
* Build `mvn clean install -DskipTests`
* Launch `cd web mvn jetty:run -Penv-dev

* git branch
* Create our own branc on top of 3.2.x
* `git remote -v` (list all remotes)
* `git remote add upstream git@github.com:geonetwork/core-geonetwork.git`
* `git remote add bogdan git@github.com:bogdanmt/core-geonetwork.git`
* `git remote -v`
* `git fetch upstream` (se met à jour avec geonetwork upstream)
* `git checkout -b oieau upstream/3.2.x`
* `git push origin oieau`
* Go see the branch on your github and make it the default branch (settings)
* `mvn clean install -DskipTests`
* `cd web `
* `mvn jetty:run -P env-dev`
* Open browser on http://localhost:8080/geonetwork

## Create your view
follow http://geonetwork-opensource.org/manuals/trunk/eng/users/customizing-application/search-ui/loadview.html

Front end in web-ui..../catalog
?view=default pour spécifier la vue
ng-app"gn_search_default" pour bootstraper l'application Angular (
Pour la partie admin, historiquement, les controller sont dans /js et les templates dans /templates
Pour les reste, on se base sur des directives, dans /components (template et code au meme endroit).

### dependency tree
Javascript (closure compiler)
Tout fichier doit avoir   goog.provide('gn_search');
avec un identifiant unique, cela dit au process de compilation javascript que ce fichier existe.
ce fichier doit etre inclu avec goog.require();

Pour la compilation javascript c'est Wro4j qui s'en occupe.
- debug
wro4j charge indépendament tous les goog.require

- production
- il minifie tout dans un fichier

Ce process nécessite un redémarrage de jetty.

Angular
Idem pour angular, sauf avec angular.module('gn_search', ['dependency'])

Globalement, il y a une relation très forte entre les goog. et les modules angular.

### Add external libary
-debug 
base-layout-cssjs-loader.xsl

-prod
https://github.com/geonetwork/core-geonetwork/blob/develop/web-ui/src/main/resources/WEB-INF/classes/web-ui-wro-sources.xml

## Ajout branche sandre
- Copier le répertoire sandre
- git add web-ui/src/main/resources/catalog/views/sandre
- git commit -m "message"
- git push origin oieau

## Pre requis

* `sudo apt-get install maven git`
* Install java 1.8

```js
  module.directive('gnMyContexts', ['$http', 'gnOwsContextService', 'gnSearchSettings',
    function($http, gnOwsContextService, gnSearchSettings) {
      return {
        restrict: 'E',
        replace: true,
        templateUrl: '../../catalog/views/default/directives/' +
        'partials/mycontext.html',
        link: function linkFn(scope, element, attrs) {
          var path = '../../catalog/views/default/data/context/';
          $http.get(path + 'contexts.json').then(function(response){
            scope.contexts = response.data;
          });

          scope.loadContext = function(name) {
            $http.get(path + name+'.xml').then(function(response) {
              gnOwsContextService.loadContext(response.data, gnSearchSettings.viewerMap);

            })
          };
        }
      };
    }
  ]);

```
