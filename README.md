package com.TicTacToe;

import java.util.Scanner;

public class TicTacToe{

	static char[][] arr = { { ' ', ' ', ' ' }, { ' ', ' ', ' ' }, { ' ', ' ', ' ' } };
	static char cur = 'X';

	static public void Board() {
		for (int i = 0; i < 3; i++) {
			System.out.println("-------------");
			for (int j = 0; j < 3; j++) {
				System.out.print("| " + arr[i][j] + " ");
			}
			System.out.println("|");
		}
		System.out.println("-------------");
	}

	static boolean isValid(int r, int c) {
		if (r < 0 || r > 2 || c < 0 || c > 2 || arr[r][c] != ' ') {
			return false;
		} else {
			return true;
		}
	}

	static boolean isWinner() {
		for (int i = 0; i < 3; i++) {
			if (arr[i][0] == cur && arr[i][1] == cur && arr[i][2] == cur) {
				return true;
			}
			if (arr[0][i] == cur && arr[1][i] == cur && arr[2][i] == cur) {
				return true;
			}
			if (arr[0][0] == cur && arr[1][1] == cur && arr[2][2] == cur) {
				return true;
			}
			if (arr[0][2] == cur && arr[1][1] == cur && arr[2][0] == cur) {
				return true;
			}

		}

		return false;

	}

	static boolean isDraw() {
		for (int i = 0; i < 3; i++) {
			for (int j = 0; j < 3; j++) {
				if (arr[i][j] == ' ') {
					return false;
				}
			}
		}
		return true;

	}

	public static void main(String[] args) {
		Scanner sc = new Scanner(System.in);
		while (true) {
			Board();
			System.out.println(cur + " Your turn.");
			System.out.println("Enter row : ");
			int r = sc.nextInt();
			System.out.println("Enter column : ");
			int c = sc.nextInt();
			if (isValid(r, c)) {
				arr[r][c] = cur;
				if (isWinner()) {
					Board();
					System.out.println(cur + " is winner.");
					break;
				}
				if (isDraw()) {
					Board();
					System.out.println("Draw the game!!!");
					break;
				}
				cur = cur == 'X' ? 'O' : 'X';

			} else {
				System.out.println("Invalid position");
				continue;
			}
		}

	}

}
