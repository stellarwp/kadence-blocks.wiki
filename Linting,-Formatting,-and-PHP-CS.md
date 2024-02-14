## Linting (ESLint)
Some rules are ignored for the time being. 
 
`npm run lint-js ./src/blocks/countup/edit.js`


## Formatting (Prettier)
Waiting until AI is merged into master before applying to whole project

Example to format a file
 
`npm run format ./src/blocks/tabs/edit.js`


## PHP CS
Example to run PHP CS on a file
 
`vendor/bin/phpcs -d memory_limit=1G -ps ./includes/advanced-form/advanced-form-duplicate.php --standard=WordPress`

To auto apply fixes, run 
  
`vendor/bin/phpcbf -d memory_limit=1G -ps ./includes/advanced-form/advanced-form-duplicate.php --standard=WordPress`
