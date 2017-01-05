Welcome to the Symfony2Veto wiki!

# Commandes utiles

    php symfony.phar new Symfony
    
    php app/console generate:bundle

    php app/console doctrine:database:create

    php app/console generate:doctrine:entity

    php app/console doctrine:schema:update --dump-sql

    php app/console doctrine:schema:update --force

    php app/console doctrine:fixtures:load

    php app/console doctrine:generate:form OCPlatformBundle:Advert

    php app/console cache:clear --env=dev

    php app/console cache:clear --env=prod
