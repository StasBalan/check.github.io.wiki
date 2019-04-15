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


<details>
  <summary>
    {a:{b:{c:{d:{e:null}}}}}
  </summary>
  <pre><code>
    var arr = ['a', 'b', 'c', 'd', 'e'];
    function newObj() {
 	return arr.reduceRight((acam, value) =>{
 		return {[value]: acam};
 	}, null);
    }
 console.log(newObj());
  </code></pre>
</details>
 