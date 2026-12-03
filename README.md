# Who painted this?

A small game that lets you guess who created a painting.

Play at https://whopaintedthis.toolforge.org/

The data comes from [Wikidata](https://www.wikidata.org/).

This project was created during the 2022
[Wikimania Hackathon](https://wikimania.wikimedia.org/wiki/Hackathon).

## Running it locally

```
npm install
npm run dev
```

## Deploying

This project is deployed on
[Toolforge](https://wikitech.wikimedia.org/wiki/Portal:Toolforge) and the
deployment configuration is in [toolforge.yaml](toolforge.yaml).

If you are a member of the `whopaintedthis` project on Toolforge, you can
deploy the latest version from Git with:

```
ssh login.toolforge.org
$ become whopaintedthis
$ toolforge deploy create
```

## Debugging

To see the logs:

```
toolforge jobs logs web
```

See also:
* https://wikitech.wikimedia.org/wiki/Help:Toolforge/Deploy_your_tool
* https://wikitech.wikimedia.org/wiki/Help:Toolforge/Building_container_images/My_first_static_tool_using_Node.js
