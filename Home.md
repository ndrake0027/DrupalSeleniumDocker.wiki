default:
  extensions:
    Drupal\MinkExtension:
    # Internal to Docker the web container is known as web not community.d8
      base_url: http://web
      javascript_session: selenium2
      selenium2:
        # Hub is name of the selenium hub service.
        wd_host: http://hub:4444/wd/hub
        browser: chrome
        # The container we are working in is Linux so the platform needs to be
        # changed to the correct type. Consult http://localhost:4444/grid/console
        # for more information.
        capabilities: { 'platform': 'LINUX', 'browserName': 'chrome', 'version': '*' }
      files_path: /Users/nick.drake/Sites/community.d8/test/

    Drupal\DrupalExtension:
      drupal:
        drupal_root: /var/www/community/build/html