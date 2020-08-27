Imho an odd feature. A tank inside a frame. It looks quite nice tho since the liquid is rendered inside 👍 

Be aware: removing the module or destroying the frame while liquid is still present, all content will be deleted (currently).

[IMAGE]
***
### Details

**Standard Interaction**:
   * With a full bucket (or other item that can output liquids on right click) in hand the frame will be filled.
   * With an empty bucket (or other item that can input liquids on right click) in hand the frame will be drained.

**Screwdriver interaction**:
   * cycle through 3 modes (even more odd!)
      * None: does nothing extra
      * Input: drains attached tanks periodically
      * Output: fills attached tanks periodically

**Config**:
   * TankFrameCapacity = The Capacity of the tank module in buckets [default=4b]
   * TankTransferRate = how many drops/s the tank transfers in input/output mode [default=162drops] (1620drops=1Bucket)
      * setting this to 0 will also disable fluid transfer
   * DropFluidOnTankRemove = Fluid will be spilled into the world flooding everything [dafault=false]