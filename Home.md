# Configuring Docker selenium for Drupal Behat testing

The following are the steps needed to get the Selenium in Docker working with Behat testing in drupal.

## Add Selenium Docker container w/ docker-composer

We use the <a href=https://github.com/elgalu/docker-selenium>elgalu/selenium</a> project; primarily for the noVNC configuration for debugging. This setup can be replaced with the <a href=https://github.com/SeleniumHQ/docker-selenium>SeleniumHQ</a> images to run truely chrome-headless.

```yaml
# Selenium hub service
  hub:
    image: elgalu/selenium
    ports:
      - 4444:4444
    networks:
      - <network_name>
    volumes:
      - /dev/shm:/dev/shm
    privileged: true
    environment:
      - SELENIUM_HUB_HOST=hub
      - SELENIUM_HUB_PORT=4444
      - GRID=true
      - CHROME=true
      - FIREFOX=false

# Chrome extension for Behat JS testing.
  chrome:
    image: elgalu/selenium
    depends_on:
      - hub
    links:
      - hub
    ports:
      - 5900:25900
      # noVNC: See what's going on by hitting http://localhost:6080 in your browser
      - 6080:26080
    networks:
      - <network_name>
    volumes:
      - /dev/shm:/dev/shm
    privileged: true
    environment:
      - NOVNC=true
      - SELENIUM_HUB_HOST=hub
      - SELENIUM_HUB_PORT=4444
      - SELENIUM_NODE_HOST={{CONTAINER_IP}}
      - SCREEN_WIDTH=1300
      - SCREEN_HEIGHT=999
      - VIDEO=false
      - GRID=false
      - CHROME=false
      - FIREFOX=false
```

** Be sure to replace `<network_name>` with the correct netowork.

## Link the web container with the `hub` and `chrome` containers

```yaml
links:
    - hub
    - chrome
```

## Configure `behat.yml` (or `behat.local.yml`) file to work with Docker

```yaml
default:
  extensions:
    Drupal\MinkExtension:
    # Base URL needs to point to the web container. If you can add an /etc/hosts 
    # entry or the name of the container hosting the site.
    # We call ours web.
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
      files_path: /<Path>/<to>/<Site>/<Test>/<Directory>
```