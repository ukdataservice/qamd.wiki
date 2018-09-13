Configuration of the QAMyData tool is done by editing a configuration (config)
file with a `.toml` extension and then telling the QAMD tool where the config
file is with the `--config` option.

## Checks

QAMD has a concept of a 'check' each check is applied to the given file using
settings specified in the configuraiton file.

Each check requires two things, a `setting` key to provide the check with
additional information, such as characters to search for or a maximum
acceptable length, and a description. The description is used in various
outputs and is configured here so that it can be changed easily.

## File Format

The configuration files all use Tom's Obvious, Minimal Language ([TOML])
format specication, this enables very simple and concise configuraiton files. 

An excerpt from a TOML file below explains the basic syntax.

```
# This is comment because the line starts with a '#'
# This is a TOML document.

# Key Value pairs
title = "TOML Example"

[owner]
name = "Tom Preston-Werner"
dob = 1979-05-27T07:32:00-08:00 # First class dates

[database]
server = "192.168.1.1"
ports = [ 8001, 8001, 8002 ]
connection_max = 5000
enabled = true

[servers]

  # Indentation (tabs and/or spaces) is allowed but not required
  [servers.alpha]
  ip = "10.0.0.1"
  dc = "eqdc10"

  [servers.beta]
  ip = "10.0.0.2"
  dc = "eqdc10"

# Line breaks are OK when inside arrays
hosts = [
  "alpha",
  "omega"
]
```

### Checks & TOML

Putting what we now know together, we can form the basic format for a configuraiton file.

```
[variable_config.odd_characters]
setting = ["!", "#", "  ", "@", "ë", "ç", "ô", "ü"]
desc = "Variable names and lables cannot contain certain 'odd' characters."

[variable_config.label_max_length]
setting = 79
desc = "Variable labels should not exceed a max length"

# Eliding or commenting a check from the config has the effect of removing it from the output.
# [value_config.label_max_length]
# setting = 79
# desc = "Value labels should not exceed a max length"
```


[TOML]: https://github.com/toml-lang/toml
