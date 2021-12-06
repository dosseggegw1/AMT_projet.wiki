# Vérifier que l'utilisateur a le role d'admin
Il faut rajouter un test dans la méthode doGet ou on vérifie si l'utilisateur est un admin.

`    @Override`
    `protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {`
        `//send to index if already connected`
        `if(request.getSession().getAttribute("role") != null && request.getSession().getAttribute("role") == "admin"){`
            `request.getRequestDispatcher("/WEB-INF/view/admin.jsp").forward(request, response);`
        `}`
        `else{`
            `response.sendRedirect("/shop");`
        `}`
    `}`