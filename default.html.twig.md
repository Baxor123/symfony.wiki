`{% extends 'base.html.twig' %}

{% block body %}
    <!-- Main jumbotron for a primary marketing message or call to action -->
    <div class="jumbotron">
        <h3>Kies uw te bestellen Pizza!</h3>
    </div>
    {% set cart = app.session.get('cart') %}
    {% set total = 0 %}
    {% set count = 0 %}

    {% if pizzas %}
        {% for key, item in cart %}
            {% for row in pizzas %}
                {% if row.id == key %}
                    {% set total = total + (row.prijs * item)  %}
                    {% set count = count + item %}
                {% endif %}
            {% endfor %}
        {% endfor %}
    {% endif %}

    <a href="{{ path('cart') }}"><button type="button" class="btn btn-info pull-right">Shopping Cart <span class="badge"> {{ count }} item(s)</span> €{{ total | number_format(2) }} </button></a>


    <div class="row">
        <div class="col-md-6">
            <table class="table">
            {% for pizza in pizzas %}
                <tr>
                    <td><img src="/uploads/documents/{{ pizza.opslagPath }}" alt="afbeelding is niet geladen, Sorry!" style=width:160px;"></td>
                    <td><b>€{{ pizza.prijs | number_format(2) }}</b></td>
                    <td>
                        <a href="{{ path('cart_add', { 'id': pizza.id }) }}"><button type="button" class="btn btn-success">Add one!</button></a>
                    </td>
                    <td>
                        <a href="{{ path('pizzas_show', { 'id': pizza.id }) }}"><button type="button" class="btn btn-info">Details</button></a>
                    </td>
                </tr>
            {% endfor %}
            </table>
        </div>
    </div>

{% endblock %}`