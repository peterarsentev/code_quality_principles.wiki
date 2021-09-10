Рассмотрим код.

    String user = ...
    if (user.equals("ROOT")) {

Если переменная user будет равна null, то программа завершится с ошибкой NullPointerException.

Чтобы этого избежать, всегда проверяют константу на переменную.

    if ("ROOT".equals(user)) {

В этом случае, если user = null, то `if` вернет false, а не NPE.