# Normes à suivre
***
Utilisez la casse Pascal (« PascalCasing ») pour nommer un class, un record ou un struct.
<pre><code>public record PhysicalAddress(
    string Street,
    string City,
    string StateOrProvince,
    string ZipCode);
</code></pre>

***

Utilisez la casse mixte (« camelCasing ») lors de l’affectation de noms private ou de internal champs, et Préfixez-les _ .

<pre><code>public class DataService
{
    private static IWorkerQueue s_workerQueue;
    [ThreadStatic]
    private static TimeSpan t_timeSpan;
}
</code></pre>

***

## Conventions de commentaires

* Placez le commentaire sur une ligne séparée, pas à la fin d'une ligne de code.

* Commencez le commentaire par une lettre majuscule.

* Terminez le texte de commentaire par un point.

* Insérez un espace entre le délimiteur de commentaire (//) et le texte du commentaire, comme illustré dans l'exemple suivant.
<code><pre>// The following declaration creates a query. It does not run
// the query.
</pre></code>

* Ne créez pas de blocs d’astérisques mis en forme autour des commentaires.

* Assurez-vous que tous les membres publics disposent des commentaires XML nécessaires fournissant des descriptions appropriées sur leur comportement.


***

## Conventions de disposition

* Utilisez les paramètres par défaut de l'éditeur de code (retrait intelligent, retrait de quatre caractères, tabulations enregistrées en tant qu'espaces). Pour plus d’informations, consultez Options, Éditeur de texte, C#, Mise en forme.

* Écrivez une seule instruction par ligne.

* Écrivez une seule déclaration par ligne.

* Si les lignes de continuation ne sont pas mises en retrait automatiquement, indentez-les à l'aide d'un taquet de tabulation (quatre espaces).

* Ajoutez au moins une ligne blanche entre les définitions des méthodes et les définitions des propriétés.

* Utilisez des parenthèses pour rendre apparentes les clauses d'une expression, comme illustré dans le code suivant.
