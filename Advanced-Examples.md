# Advanced Examples
Everything below is an an advanced example, and will require knowledge about XBS.
***
### Vector3
Using classes to create Vector3s inside XBS. This demonstrates classes, advanced object methods, and math regarding 3d vectors.
```
#> Vector3 Class <#
class Vector3 {
	construct=func(self,x,y,z){
		self:x=x;
		self:y=y;
		self:z=z;
	};
	ToString=func(self){
		send self.x+", "+self.y+", "+self.z;
	};
	Magnitude=func(self){
		send math.sqrt((self.x^2)+(self.y^2)+(self.z^2));
	};
	Normalize=func(self){
		set Mag = self::Magnitude();
		send new Vector3 with [self.x/Mag,self.y/Mag,self.z/Mag];
	};
	Dot=func(self,v2){
		send (self.x*v2.x)+(self.y*v2.y)+(self.z*v2.z);
	};
	__add=func(self,x){
		if (type(x)=="object"){
			send new Vector3 with [self.x+x.x,self.y+x.y,self.z+x.z];
		} else {
			send new Vector3 with [self.x+x,self.y+x,self.z+x];
		}
	};
	__sub=func(self,x){
		if (type(x)=="object"){
			send new Vector3 with [self.x-x.x,self.y-x.y,self.z-x.z];
		} else {
			send new Vector3 with [self.x-x,self.y-x,self.z-x];
		}
	};
	__mul=func(self,x){
		if (type(x)=="object"){
			send new Vector3 with [self.x*x.x,self.y*x.y,self.z*x.z];
		} else {
			send new Vector3 with [self.x*x,self.y*x,self.z*x];
		}
	};
	__div=func(self,x){
		if (type(x)=="object"){
			send new Vector3 with [self.x/x.x,self.y/x.y,self.z/x.z];
		} else {
			send new Vector3 with [self.x/x,self.y/x,self.z/x];
		}
	};
	__pow=func(self,x){
		if (type(x)=="object"){
			send new Vector3 with [self.x^x.x,self.y^x.y,self.z^x.z];
		} else {
			send new Vector3 with [self.x^x,self.y^x,self.z^x];
		}
	};
	__mod=func(self,x){
		if (type(x)=="object"){
			send new Vector3 with [self.x%x.x,self.y%x.y,self.z%x.z];
		} else {
			send new Vector3 with [self.x%x,self.y%x,self.z%x];
		}
	};
	Reflect=func(self,v2){
		set Normal = self::Normalize();
		set Direction = v2::Normalize();
		send (Normal*(2*Normal::Dot(Direction)))-Direction;
	};
}

#> Vector3 Test <#

set Direction = new Vector3 with [1,1,0]; #Directional vector
set Normal = new Vector3 with [0,1,0]; #Surface normal
set Reflected = Normal::Reflect(Direction); #Reflected directional vector
#> Normalize base vectors for logging <#
Direction = Direction::Normalize();
Normal = Normal::Normalize();

log("Direction: ",Direction::ToString());
log("Normal: ",Normal::ToString());
log("Reflected: ",Reflected::ToString());
```
***
### Reverse Word Game
The code below is the first game made in XBS. It prompts you to reverse a given word. If you get it incorrect you lose.
```
set Game = {
	Name="XBS Game";
	Words=["hello";"xbs";"game";"test";"play";"cool";"work";"office","world";"earth";"html";"css";"code";"math";"string";"number";"array";"object"];
	Failed=false;
	Points=0;
	Interval=null;
	Play=func(self){
		set Word = self.Words[rnd(0;(?self.Words)-1)];
		set Response = window->prompt("Input the word '"+Word+"' 
 backwards");
		if (string.reverse(Word)!=Response){
			self:Failed=true;
		}
		del Word;del Response;
	};
	Start=func(self){
		log("Welcome to "+self.Name+"!");
		self:Interval=window->setInterval(func(){
			self::Play();
			if (self.Failed){
				window->clearInterval(self.Interval);
				log("Sorry, you failed! You got "+self.Points+" Points!");
			} else {
				log("Correct!");
				self:Points+=1;
			}
		},1000);
	};
};

Game::Start();
```
***
### Holder using `using`
The code below is an example of using the keyword `using`. Although it wouldn't be worth it for something like this, it's just an example showing how it could be used.
```
set Holder = {
	Props={};
	NewProp=func(self,Name,Value){
		using self{
			Props:[Name]=Value;
		}
	};
	GetProp=func(self,Name){
		using self{
			send Props[Name];
		}
	}
}

Holder::NewProp("Hello","World!");
log(Holder::GetProp("Hello"));
```
More advanced examples coming soon...