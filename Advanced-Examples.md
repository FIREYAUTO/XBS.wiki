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
More advanced examples coming soon...