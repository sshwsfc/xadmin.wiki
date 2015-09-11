Xadmin foi estruturado como um app Django e por isso, é facil de configurar.

O procedimento de configuração é bem simples **[Documentação criar/registrar novos apps](https://docs.djangoproject.com/en/1.7/intro/tutorial01/)**

Uma vez que xadmin esteja instalado no ambiente do seu interpretador Python,
dentro de seu projeto Django - no script **settings.py** - basta adicioná-lo a 
a variável `INSTALLED_APPS`, como a seguir:

```
INSTALLED_APPS = (
  ...
  'xadmin'
)
```

Xadmin define modelos que precisam ser sincronizados (ou melhor migrados), por isso se faz
necessário rodar o comando `syncdb` do script **manage.py** de Django.

```
python manage.py syncdb
```

Após realizar o prodimento acima, basta registrar a url do site **[Registrando urls](https://docs.djangoproject.com/en/1.7/topics/http/urls/)**, dentro do script **urls.py**
do seu projeto.

```
urlpatterns = patterns("",
    url(r'^xadmin/', include(xadmin.site.urls))
)
```

E rodar o site (ainda com as configurações padrão), no endereço
`http://127.0.0.1:8000/xadmin/`
