
```
uvx cookiecutter-pypackage \
    full_name="Fenil" \
    email="fenildomadiya2001@gmail.com" \
    github_username="fad1105" \
    project_name="hackerearth" \
    project_slug="hackerearth" \
    project_short_description="hackerearth package" \ 
    pypi_package_name="hackerearth"
```


```
mkdir -p services stores helpers

	touch \
	enums.py \
	models.py \
	exceptions.py \
	main.py \
	helpers/utils.py \
	services/service.py \
	stores/store.py
```


```
uv sync
```

```
uv pip list
```


```
uv venv
```


```
mkdir -p services stores helpers

touch \
enums.py \
models.py \
exceptions.py \
main.py \
helpers/utils.py \
services/service.py \
stores/store.py
```