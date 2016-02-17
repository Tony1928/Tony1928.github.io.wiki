===Python===
<pre>
def leap_year(year)
  return (year % 4 == 0 && year % 100 != 0 || year % 400 == 0)
</pre>

===Erlang===
<pre>
is_leap_year(Year) when Year rem 400 =:= 0 -> true;
is_leap_year(Year) when Year rem 100 =:= 0 -> false;
is_leap_year(Year) when Year rem   4 =:= 0 -> true;
is_leap_year(_)                            -> false.
</pre>

===Ruby===
<pre class="ruby">
def leap_year?(year)
  year % 4 == 0 && year % 100 != 0 || year % 400 == 0
end
</pre>
or
<pre class="ruby">
require 'date'
Date.new(year).leap?
</pre>

