class AviatorGame {
  constructor() {
    this.multiplier = 1.0;
    this.gameRunning = false;
    this.players = {};
  }

  startGame() {
    this.gameRunning = true;
    this.multiplier = 1.0;
    this.crashPoint = Math.random() * 100 + 1; // Random crash point between 1 and 100
    this.interval = setInterval(() => {
      if (this.gameRunning) {
        this.multiplier += 0.1;
        this.checkCrash();
      }
    }, 100); // Update multiplier every 100ms
  }

  placeBet(playerId, amount) {
    this.players[playerId] = {
      betAmount: amount,
      cashOutMultiplier: null,
    };
  }

  cashOut(playerId) {
    if (this.players[playerId] && this.gameRunning) {
      this.players[playerId].cashOutMultiplier = this.multiplier;
      this.players[playerId].winnings = this.players[playerId].betAmount * this.players[playerId].cashOutMultiplier;
      console.log(`Player ${playerId} cashed out at ${this.players[playerId].cashOutMultiplier}x`);
      return this.players[playerId].winnings;
    }
    return 0;
  }

  checkCrash() {
    if (this.multiplier >= this.crashPoint) {
      this.crash();
    }
  }

  crash() {
    this.gameRunning = false;
    clearInterval(this.interval);
    console.log("Plane crashed!");
    for (let playerId in this.players) {
      if (!this.players[playerId].cashOutMultiplier) {
        console.log(`Player ${playerId} lost their bet.`);
      }
    }
  }
}

// Example usage
let game = new AviatorGame();
game.startGame();
game.placeBet("player1", 100);
setTimeout(() => {
  game.cashOut("player1");
}, 2000); // Cash out after 2 seconds
