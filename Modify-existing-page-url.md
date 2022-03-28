1. Goes into the `urls.py` file within your site\app folder accordingly to the context and structure. I always use the Django canonical hierarchy, so the main project `ursl.py` just `includes` the link to the `urls.py`  of each single app (es. `one_page`).
2. Modify the existing url accordingly to your needs:

```python
# landing_page\one_page\urls.py

from django.urls import path
from . import views

app_name = 'one_page'

urlpatterns = [
    path('', views.HomePage.as_view(), name='home_page'),
    path('about_new_url/', views.AboutPage.as_view(), name='about_page'),
]
```
3.Modify urls endpoint if any in the `<href>` and `{% url %}` of your project

4. Save and run