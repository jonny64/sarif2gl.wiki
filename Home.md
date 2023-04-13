`sarif2gl` is a tool designed to deliver [SAST](https://docs.gitlab.com/ee/user/application_security/sast) results to [gitlab](https://about.gitlab.com) [merge requests](https://docs.gitlab.com/ee/user/project/merge_requests) discussions

Usage:

`.gitlab-ci.yml`:

```

stages:
  - build
  - sast
  - upload

...

sarif2gl:
  rules:
    - if: $CI_MERGE_REQUEST_IID
      when: always
    - when: never
  interruptible: true
  variables:
    GIT_STRATEGY: none
  stage: upload
  tags:
    - docker
  image: sdl.registry.company.ru/sarif2gl:1.0
  script:
    - if [[ -z "$(ls -a ./*.sarif)" ]]; then exit 0; fi;
    - node sarif2gl.js *.sarif
```