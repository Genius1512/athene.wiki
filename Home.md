# Athene Wiki

This is the official Athene wiki page.

## Table Of Contents

- [Athene as an executable](#athene_as_an_executable)
- [Athene webpage](#athene_webpage)

## Athene as an executable

The Athene.exe file is located in /bin/Athene.exe. It is a Command Line application and currently you have to open it through the console.
```batch
$ Athene.exe (args)
```

### Commands

#### data

##### get

To get a user's profile, run `$ Athene.exe data get <identifier>` \
Example:
```batch
$ Athene.exe data get max.mustermann
max.mustermann's profile:
    name: Mustermann, Max
    id: 696969
    class: unknown
    hash: unknown
```

##### search

You can search through the data using `$ Athene.exe data search <search term>` \
Example:
```batch
$ Athene.exe data search mustermann
Results:
    max.mustermann
    hans.mustermann

## Athene Webpage

Not implemented yet