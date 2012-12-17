Place to discuss about the sharing format for the recipes :
* Suggestion by Daniel and example : [[file:rspml10draft.xsd]] [[file:example.xml]]
** It would be better to have a child node for every tag. I also think it would be useful to add an attribute to determine the type of tag (Category, cuisine, ethny, difficulty). Also, we might want to allow hierarchical structure for the tags (Asian/Japanese...).
** The Ingredients section needs a way to specify a "group" of ingredients. And what about "ingredient" that are in fact reference to another recipe (A sauce recipe for example). Should the "sub-recipe" ingredients and steps be included in the same file. My suggestion is to allow the definition of more than one recipe per file.
*** //In the current Gourmet format, we use the tag <inggroup> to do this -- works quite simply.// //Gourmet uses the <ingref> tag to encode recipes referred to as ingredients. -- Tom//
** We need to be able to specify a range of amount. (2-3 apples, 2-4 cups of flour)
*** //In the current Gourmet format, we just store the amount as text. "2-3" would go in as "2-3". Gourmet already knows how to turn that into an internal representation of numbers (and it knows how to do the same for 2 1/2 - 5 1/2 as well). One of the things Gourmet's current format does a good job of is avoiding overengineering the format. We can have a DTD specify exactly what we mean -- with a range element and different types of amounts for numeric amounts of descriptive amounts etc etc, but in the end all that does is put more demand on the program to do more processing on import and export, and it makes it much harder to do a simple job, for example, displaying the XML format in human-readable form. So I guess I'd say, before we do something fancier than recording the amount of text, I'd need a convincing use case where having the extra info in the XML would make a difference. -- Tom//
** Something really cool would be to have reference to the ingredients in the instructions. It is something that plugins can take advantage of to highlight the needed ingredients for a step (a kind of walkthrough) for example.
*** //This is a cool idea. It assumes an interface that uses "steps" -- I'm not sure how useful this is. Gourmet just uses paragraphs and allows users the flexibility to type things however they like. I've worked on another project that used steps to allow users to page through different parts of a recipe. I'm not totally convinced that steps provides you anything that paragraphs don't. The ingredient highlighting is one use case where it might help, but the same thing can be achieved by grouping ingredients in a way that matches steps -- i.e. "sauce", "marinade", etc.//, //as is done in many cookbooks.// -- Tom
** To allow all that, we need a way to refer to certain objects. So we need to specify nternal file ids.
** Some Recipes websites use "Yields" instead of "Servings" because a recipe can yield 2 cups of...so even if Gourmet will still refer to servings for now, we might want to use yield
*** //Absolutely -- Gourmet should be changed to use yield instead of servings. It will be simple to update old databases to do it. For me, the problem is only an interface problem -- it means adding one more control to the interface.// -- Tom
** We might want to incorporate a Instruments node for future use (e.g. : this recipe need a balance)
*** //I think "Equipment" is the normal term. People have asked for this in the past. I figure you can use the "Notes" field for this, but I guess others disagree. It's another place where a plugin might come in handy.//
** We need a way to specify that an ingredient is optionnal or an alternative to another one.
*** //Gourmet does this already -- it just uses an option attribute on the ingredient tag. I just noticed, though, that my export of my database sometimes includes some (optional) in the text of the ingredient item (how Gourmet displays optional ingredients) rather than using the tag// -- //a bug worth hunting down. -- Tom//
** Should instructions support markup ? Or at least some tags ? What if the instructions are not divised in steps ?
*** //Absolutely. Gourmet does this again in the simplest way possible -- we store pango-allowed markup in escaped format in our XML format. Not very "pretty", but easy to process and functional. Obviously this doesn't feel "right" but the further I get in this project, the more I'm learning not to overengineer, so again, I'd like a compelling use-case for doing this another way before we do it another way :)// -- Tom
* A example with some of the suggestions I made (Louis-Francis) :
[[code format="xml"]]
<file xmlns="http://www.recipemanager.org" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
<tags>
    <tag id="1" type="ethny">Asian</tag>
</tags>
<recipe id="1">
    <name>Biscuit chinois</name>
    <description>Humm...cookie</description>
    <picture type="jpeg">BLABLABLA</picture>
    <tags>
        <tag id="2" type="category">Desert</tag>
        <tag id="3" parent="1" type="ethny">China</tag>
        <tag id="4" type="difficulty">Difficult</tag>
    </tags>
    <yield unit="serving">4</yield>
    <times>
        <time id="1" type="cooking">600</time>
        <time id="2" type="preparation">600</time>
        <time id="3" type="inactive">5000</time>
    </times>
    <ingredients>
        <group id="1">Pâte</group>
        <group id="2">Garniture</group>
        <ingredient id="1" group="1">
            <item>Flour</item>
            <amount unit="cup" type="min">3</amount>
            <amount unit="cup" type="max">4</amount>
        </ingredient>
        <ingredient id="2" group="1">
            <item>Egg</item>
            <amount unit="none">3</amount>
        </ingredient>
        <ingredient id="3" group="2">
            <item>Rasberry jam</item>
            <amount unit="cup">3</amount>
        </ingredient>
        <ingredient id="4" group="2" alternative="3">
            <item type="recipe" id="2"/>
            <amount unit="time">2</amount>
        </ingredient>
    </ingredients>
    <instruments>
        <instrument id="1">
            <name>Plaque</name>
        </instrument>
    <instrument>
    <directions>
         <step id="1">Mix together the ingredients for the <ref type="group" id="1">pâte</ref>.</step>
         <step id="2">Incorporate the <ref type="group" id="2">garniture</ref>.</step>
         <step id="3">Placer sur la <ref type="instrument" id="1">plaque</ref>.</step>
         <step id="4">Mettre au four à <temp unit="celsius">400</temp> pendant <ref type="time" id="1">2 minutes</ref>.</step>
    </directions>
</recipe>
<recipe id="2">
    <name>Sauce à biscuit</name>
    <description>Humm...cookie sauce</description>
    <yield unit="cup">2</yield>
    <tags>
        <tag id="2" />
        <tag id="3" />
        <tag id="5" type="difficulty">Easy</tag>
    </tags>
    <ingredients>
        <ingredient id="5">
            <item>Sugar</item>
            <amount unit="cup">1</amount>
        </ingredient>
        <ingredient id="6">
            <item density="4">Milk</item>
            <amount unit="cup">1</amount>
        </ingredient>
        <ingredient id="7">
            <item>Coconut</item>
            <amount unit="cup">1</amount>
            <optional>True</optional>
        </ingredient>
    <ingredients>
    <instruments>
        <instrument id="2">
            <name>Batteur</name>
            <optional>True</optional>
        </instrument>
    <instrument>
    <directions>
        <step id="5">Mix the <ref type="ing" id="5">sugar</ref> and the <ref type="ing" id="6">milk</ref>.</step>
        <step id="6">Wait</step>
        <step id="7">Repeat <ref type="step" id="6">previous step</ref>.</step>
    </directions>
</recipe>
[[code]]

Here's a snipped of Gourmet's current format. Again -- so far I'm not seeing any major differences, so I'm not convinced it would be worth coding time to change formats dramatically.

[[code format="xml"]]
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE gourmetDoc>
<gourmetDoc>
	<recipe id="1">
		<title>
			Fancy Ingredient Grouping
		</title>
		<rating>
			4/5 stars
		</rating>
		<ingredient-list>
			<inggroup>
				<groupname>
					Dressing
				</groupname>
				<ingredient>
					<amount>
						1/2
					</amount>
					<unit>
						tsp.
					</unit>
					<item>
						red pepper flakes
					</item>
					<key>
						red pepper flakes
					</key>
				</ingredient>
				<ingredient>
					<amount>
						1
					</amount>
					<item>
						handful oregano
					</item>
					<key>
						handful oregano
					</key>
				</ingredient>
				<ingredient>
					<amount>
						1
					</amount>
					<item>
						handful basil
					</item>
					<key>
						basil, handful
					</key>
				</ingredient>
				<ingredient>
					<amount>
						1/4
					</amount>
					<unit>
						c.
					</unit>
					<item>
						balsamic vinegar
					</item>
					<key>
						vinegar, balsamic
					</key>
				</ingredient>
				<ingredient>
					<amount>
						1/4
					</amount>
					<unit>
						c.
					</unit>
					<item>
						olive oil
					</item>
					<key>
						oil, olive
					</key>
				</ingredient>
			</inggroup>
			<inggroup>
				<groupname>
					Pasta Salad Base
				</groupname>
				<ingredient>
					<item>
						feta cheese
					</item>
					<key>
						cheese, feta
					</key>
				</ingredient>
				<ingredient>
					<amount>
						12
					</amount>
					<unit>
						oz.
					</unit>
					<item>
						whole-wheat pasta
					</item>
					<key>
						pasta, whole-wheat
					</key>
				</ingredient>
			</inggroup>
			<inggroup>
				<groupname>
					Add cold:
				</groupname>
				<ingredient>
					<amount>
						1
					</amount>
					<item>
						handful kalamata olives
					</item>
					<key>
						handful kalamata olives
					</key>
				</ingredient>
				<ingredient>
					<amount>
						2
					</amount>
					<item>
						tomatoes
					</item>
					<key>
						tomato
					</key>
				</ingredient>
				<ingredient>
					<amount>
						1
					</amount>
					<item>
						cucumber
					</item>
					<key>
						cucumber
					</key>
				</ingredient>
			</inggroup>
			<inggroup>
				<groupname>
					Saute and add
				</groupname>
				<ingredient>
					<amount>
						1
					</amount>
					<item>
						red pepper
					</item>
					<key>
						red bell pepper
					</key>
				</ingredient>
				<ingredient>
					<amount>
						1
					</amount>
					<item>
						bell pepper
					</item>
					<key>
						bell pepper, green
					</key>
				</ingredient>
				<ingredient>
					<amount>
						4
					</amount>
					<unit>
						oz.
					</unit>
					<item>
						mushrooms
					</item>
					<key>
						mushrooms
					</key>
				</ingredient>
			</inggroup>
		</ingredient-list>
	</recipe>
	<recipe id="2">
		<title>
			Formatting
		</title>
		<category>
			Dessert
		</category>
		<rating>
			5/5 stars
		</rating>
		<preptime>
			20 minutes
		</preptime>
		<servings>
			5
		</servings>
		<ingredient-list>
			<ingredient>
				<amount>
					1
				</amount>
				<unit>
					c.
				</unit>
				<item>
					sugar
				</item>
				<key>
					sugar, white
				</key>
			</ingredient>
		</ingredient-list>
		<instructions>
			&amp;lt;b&amp;gt;This should be in bold&amp;lt;/b&amp;gt;
This should be plain
&amp;lt;i&amp;gt;This&amp;lt;/i&amp;gt; should be in italics, &amp;lt;u&amp;gt;this&amp;lt;/u&amp;gt; should be underline, and &amp;lt;u&amp;gt;&amp;lt;b&amp;gt;&amp;lt;i&amp;gt;this should be everything that is special!&amp;lt;/i&amp;gt;&amp;lt;/b&amp;gt;&amp;lt;/u&amp;gt;
		</instructions>
	</recipe>
	<recipe id="3">
		<title>
			Link Recipe
		</title>
		<source>
			Google
		</source>
		<link>
			http://www.google.com
		</link>
		<servings>
			4
		</servings>
		<ingredient-list>
			<ingredient>
				<amount>
					1
				</amount>
				<unit>
					cup
				</unit>
				<item>
					sugar
				</item>
				<key>
					sugar, white
				</key>
			</ingredient>
			<ingredient>
				<amount>
					2
				</amount>
				<unit>
					cups
				</unit>
				<item>
					flour
				</item>
				<key>
					flour, all purpose
				</key>
			</ingredient>
			<ingredient>
				<amount>
					1
				</amount>
				<unit>
					cup
				</unit>
				<item>
					butter
				</item>
				<key>
					butter
				</key>
			</ingredient>
		</ingredient-list>
		<instructions>
			This recipe is really radical. What you do is start with some ingredients and then google them.
		</instructions>
		<modifications>
			This is a lovely note.
		</modifications>
	</recipe>
	<recipe id="4">
		<title>
			Ranges
		</title>
		<category>
			Dessert
		</category>
		<cuisine>
			Asian/Thai
		</cuisine>
		<source>
			Epicurious
		</source>
		<rating>
			1.5/5 stars
		</rating>
		<preptime>
			1/2 hour
		</preptime>
		<cooktime>
			20 minutes
		</cooktime>
		<servings>
			4
		</servings>
		<ingredient-list>
			<ingredient>
				<amount>
					2-4
				</amount>
				<item>
					carrots
				</item>
				<key>
					carrot
				</key>
			</ingredient>
			<ingredient>
				<amount>
					1-3
				</amount>
				<item>
					onions
				</item>
				<key>
					onion
				</key>
			</ingredient>
			<ingredient>
				<amount>
					1 1/2-2 3/4
				</amount>
				<unit>
					tsp.
				</unit>
				<item>
					sugar
				</item>
				<key>
					sugar, white
				</key>
			</ingredient>
			<ingredient>
				<amount>
					2 1/4-4 1/2
				</amount>
				<unit>
					c.
				</unit>
				<item>
					flour
				</item>
				<key>
					flour, all purpose
				</key>
			</ingredient>
		</ingredient-list>
		<instructions>
			This isn't a real recipe!
&amp;lt;i&amp;gt;But this should be in italics&amp;lt;/i&amp;gt;
&amp;lt;b&amp;gt;And this should be in bold&amp;lt;/b&amp;gt;
This recipe should have 1 and 1/2 stars.
		</instructions>
		<modifications>
			And these are notes.
		</modifications>
	</recipe>
	<recipe id="5">
		<title>
			Recipe with Image and Times
		</title>
		<category>
			Dessert
		</category>
		<cuisine>
			Asian/Chinese
		</cuisine>
		<source>
			Tom
		</source>
		<rating>
			4/5 stars
		</rating>
		<preptime>
			1/2 hour
		</preptime>
		<cooktime>
			20 minutes
		</cooktime>
		<servings>
			4
		</servings>
		<image format="jpeg">
<![CDATA[raw-jpeg-data]]></image>
	</recipe>
	<recipe id="6">
		<title>
			Reference Recipe
		</title>
		<rating>
			3/5 stars
		</rating>
		<servings>
			3
		</servings>
		<ingredient-list>
			<ingref amount="1" refid="4">
				Ranges
			</ingref>
		</ingredient-list>
		<instructions>
			This recipe called our other reference recipe as an ingredient.
		</instructions>
	</recipe>
	<recipe id="13">
		<title>
			Duplicate Title
		</title>
		<instructions>
			This is the first of two duplicates.
		</instructions>
	</recipe>
	<recipe id="14">
		<title>
			Duplicate Title
		</title>
		<instructions>
			This is the second of two duplicates.
		</instructions>
	</recipe>
</gourmetDoc>
[[code]]