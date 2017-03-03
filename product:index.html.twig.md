`
{% block body %}
    {% if is_granted("ROLE_ADMIN") %}
        <!-- Main jumbotron for a primary marketing message or call to action -->
        <div class="jumbotron">
            <h1>pizzas edit</h1>
        </div>

        {% form_theme edit_form 'bootstrap_3_horizontal_layout.html.twig' %}
        {{ form_start(edit_form) }}
            {{ form_widget(edit_form) }}
            <button type="submit" class="btn btn-primary center-block col-lg-3">Save</button>
        {{ form_end(edit_form) }}

        <a href="{{ path('pizzas_index') }}"><button type="button" class="btn btn-info">Back to the list</button></a>

        {{ form_start(delete_form) }}
            <button type="submit" class="btn btn-danger pull-right">Delete</button>
        {{ form_end(delete_form) }}
    {% else %}
        <h3>U moet eerst aanmelden als adminuser!</h3>
    {% endif %}
{% endblock %}


`