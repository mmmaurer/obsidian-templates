[!note] Page <%= it.pageLabel %>

<%= it.imgEmbed %><mark style="<%- if (it.color) { _%> background-color: <%= it.color %>; <%_ } -%>"><%= it.text %></mark> 
<% if (it.comment) { %>
---
<%= it.comment %>
<% } %>