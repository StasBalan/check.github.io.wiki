<details>
  <summary>
    (1).plus(2).minus(1).mull(2)
  </summary>
  <div>
<pre><code>
    Number.prototype.plus= function (value) {
	return this + value;
    }

    Number.prototype.minus = function (value) {
	return this - value;
    }

    Number.prototype.mull = function (value) {
 	return this * value;
    }
    console.log((1).plus(2).minus(1).mull(2));
</code></pre>
  </div>
</details>


<details>
  <summary>
    fact(5)
  </summary>
  <pre><code>
    function fact(n) {
      if(n!=1) {
 	return n * fact(n-1);
      }else{
        return n;
      }
    }
   console.log(fact(1));
  </code></pre>
</details>

<p><code>
    function checkParent (src, dest) {<Br>
     while (src != null) {<Br>
       if (src.tagName == dest) return src<Br>
        src = src.parentElement<Br>
     }<Br>
     return null<Br>
    }</code></p>


 



 var arr = ['a', 'b', 'c', 'd', 'e'];
 function bagration() {
 	return arr.reduceRight((acam, value) =>{
 		return {[value]: acam};
 	}, null);
 }
 console.log(bagration());